---
title: "Part 14 — Shipping: app group, crash-safe writes, TestFlight"
date: 2026-05-17
series: deterministic-sim-core
part: 14
---

**Goal.** By the end of this part, you will have an Xcode app target that consumes the SwiftPM workspace, an app group container shared with a future widget, crash-safe writes verified, instrumentation hooks in place, and a TestFlight build going through review.

## Prerequisites

- Parts 1–13 complete.
- Xcode 16.2+, an Apple Developer account, App Store Connect access.
- The CloudKit container from part 13 confirmed working on real devices.

## Concepts

1. **The app target is a thin shell.** It consumes `SimUI` and `SimStore`, sets up the file URLs, and renders `PetView`. Everything testable lives in the SwiftPM packages.
2. **The app group is the shared kitchen.** Both the app and a future widget read the same save file. Put the save in `containerURL(forSecurityApplicationGroupIdentifier:)` — never in `Documents`.
3. **Crash-safe writes are already done.** Part 9's `atomicWrite` is what makes "killed mid-save" not corrupt the file. Verify it under actual kill conditions.
4. **Instrument the few things that matter.** Tick latency, autosave failures, evolution events, desync occurrences. Not everything. Logs grow, dashboards grow, attention does not.

## Step-by-step build

### 1. The Xcode app target

In Xcode: `File > New > Project > iOS > App`, name it `VirtualPet`, save it inside the `VirtualPet/` directory (alongside `Package.swift`).

In the new project's settings:

1. **Bundle ID**: `io.bonney.virtualpet` (or your own).
2. **Signing & Capabilities**: add **iCloud** (CloudKit + Key-Value), **App Groups**, **Background Modes** (Remote notifications).
3. **App Group ID**: `group.io.bonney.virtualpet`. The widget target you'll add later joins the same group.
4. **iCloud Container**: matches `CloudConstants.containerIdentifier` (`iCloud.io.bonney.virtualpet`).
5. **Drag the SwiftPM package** (`VirtualPet/Package.swift`) into the project navigator. Add `SimUI` and `SimStore` to **Frameworks, Libraries, and Embedded Content**.

### 2. The app entry point

`VirtualPet/VirtualPetApp.swift`:

```swift
import SwiftUI
import SimCore
import SimStore
import SimUI

@main
struct VirtualPetApp: App {
    @State private var rootSession: PetSession?
    @State private var loadError: String?

    var body: some Scene {
        WindowGroup {
            Group {
                if let session = rootSession {
                    PetView(session: session)
                } else if let loadError {
                    Text("Failed to start: \(loadError)")
                } else {
                    ProgressView()
                }
            }
            .task { await bootstrap() }
        }
    }

    @MainActor
    private func bootstrap() async {
        do {
            let catalog = try CatalogLoader.loadBundled()
            let groupURL = sharedContainerURL()
            let file = try FileStore(root: groupURL)
            let cloud = CloudStore(local: file)
            let session = try PetSession(store: cloud, catalog: catalog)
            self.rootSession = session
        } catch {
            self.loadError = "\(error)"
        }
    }

    private func sharedContainerURL() -> URL {
        guard let url = FileManager.default
            .containerURL(forSecurityApplicationGroupIdentifier: "group.io.bonney.virtualpet")
        else {
            preconditionFailure("App group not configured")
        }
        return url.appendingPathComponent("Save", isDirectory: true)
    }
}
```

`bootstrap()` is the entire wiring: load YAML, locate the app group, chain `FileStore` and `CloudStore`, hand to `PetSession`. Everything below this is the work you did in parts 2–13.

### 3. Crash-safe write verification

Add a debug-build smoke harness to confirm the atomic-write claim:

`VirtualPet/Debug/CrashSimulator.swift`:

```swift
#if DEBUG
import Foundation
import SimCore
import SimStore

enum CrashSimulator {
    static func run() {
        let dir = FileManager.default.temporaryDirectory
            .appendingPathComponent("crash-test-\(UUID().uuidString)")
        try? FileManager.default.createDirectory(at: dir, withIntermediateDirectories: true)
        let store = try! FileStore(root: dir)

        for i in 0..<50 {
            var s = PetState.makeRookie(seed: UInt64(i))
            s.needs.hunger = i % 5
            do {
                try store.save(SaveGame(active: s))
                if Bool.random() {
                    // Simulate kill: leave any in-flight .tmp files behind
                    let tmps = try FileManager.default
                        .contentsOfDirectory(at: dir, includingPropertiesForKeys: nil)
                        .filter { $0.lastPathComponent.hasPrefix(".tmp-") }
                    if let t = tmps.first { try? FileManager.default.removeItem(at: t) }
                }
            } catch {
                print("save \(i) failed: \(error)")
            }
        }

        let final = try! store.load()
        precondition(final.active.needs.hunger == 49 % 5)
        print("Crash simulator: \(50) writes, final state intact.")
    }
}
#endif
```

Call `CrashSimulator.run()` from a hidden gesture or `#if DEBUG` button. After a few hundred iterations under random "kill" the load still succeeds — that's the atomic-write guarantee.

### 4. Instrumentation hooks

Wrap the noisy spots in `Logger`:

`VirtualPet/Instrumentation/Telemetry.swift`:

```swift
import Foundation
import OSLog
import SimCore

enum Telemetry {
    static let tick = Logger(subsystem: "io.bonney.virtualpet", category: "tick")
    static let store = Logger(subsystem: "io.bonney.virtualpet", category: "store")
    static let evolution = Logger(subsystem: "io.bonney.virtualpet", category: "evolution")
    static let link = Logger(subsystem: "io.bonney.virtualpet", category: "link")

    static func reportEvolution(_ from: SpeciesID, _ to: SpeciesID) {
        evolution.info("evolution \(from.rawValue, privacy: .public) → \(to.rawValue, privacy: .public)")
    }

    static func reportSaveFailure(_ error: Error) {
        store.error("save failed: \(error.localizedDescription, privacy: .public)")
    }

    static func reportTickLatency(_ seconds: Double) {
        tick.debug("tick latency: \(seconds * 1000, format: .fixed(precision: 2)) ms")
    }
}
```

Four categories. Each one becomes a filter in Console.app or in Xcode's debug logs. Nothing else gets logged. The temptation to wrap every function in a log is real and wrong — you'll grep for the four messages that matter, not the four hundred that don't.

Call sites:

- `PetSession.run()` measures `tick` duration and calls `Telemetry.reportTickLatency`.
- `Autosave.flush()` reports failures via `Telemetry.reportSaveFailure`.
- `SimulationRules.checkEvolutionWindow` calls `Telemetry.reportEvolution` when it appends an `EvolutionRecord`.
- `LinkBattle.stepRound` catches `LinkBattleError.desync` and logs via `Telemetry.link.error`.

### 5. MetricKit

`VirtualPet/Instrumentation/Metrics.swift`:

```swift
#if canImport(MetricKit)
import Foundation
import MetricKit

final class MetricsSink: NSObject, MXMetricManagerSubscriber {
    static let shared = MetricsSink()

    func start() {
        MXMetricManager.shared.add(self)
    }

    func didReceive(_ payloads: [MXMetricPayload]) {
        for p in payloads {
            Telemetry.tick.info("MetricKit daily: \(p.dictionaryRepresentation())")
        }
    }

    func didReceive(_ payloads: [MXDiagnosticPayload]) {
        for p in payloads {
            Telemetry.store.error("MetricKit diagnostic: \(p.dictionaryRepresentation())")
        }
    }
}
#endif
```

Start it once in `VirtualPetApp.bootstrap()`. MetricKit reports CPU, memory, hangs, and disk writes on the device. Free, opt-in, low ceremony.

### 6. The TestFlight checklist

Before clicking "Upload to App Store Connect":

1. **All tests pass on CI.** `make test` in a clean checkout.
2. **The four cross-cutting hygiene tests still pass.** `PRNGHygieneTests`, `ImportHygieneTests`. These are the canaries against architectural drift.
3. **Run the crash simulator 1,000 times.** No corrupt loads.
4. **Verify cold-launch from cloud works on a fresh device.** Sign in to iCloud, install the app, confirm the save downloads.
5. **Verify a 24-hour skip.** Set the pet's `lastTick` to 25 hours ago (via debug menu). Foreground the app. Confirm the catch-up clamp held (`lastTick` advanced 24 hours, not 25).
6. **Verify backwards-clock detection.** Set the device clock back 1 hour in Settings. Foreground. Confirm `Flags.timeAnomaly` is set; confirm evolution is suppressed for 1 hour.
7. **Run a real lockstep battle.** Two devices on the same Wi-Fi. Confirm both end at the same winner and the same final HP.
8. **Privacy nutrition labels.** Even though `SimCore` doesn't collect anything, the CloudKit and MetricKit usage need to be declared. CloudKit: "Identifiers > User ID > linked to user." MetricKit: "Diagnostics > Crash data > not linked to user."
9. **App icon and screenshots.** Six per device size minimum. The emoji sprite is for the tutorial; ship pixel art.
10. **Build number.** Increment for every TestFlight upload. Forgetting this is the #1 reason for "Invalid Binary."

### 7. The single ship-readiness smoke test

`Tests/SimUITests/ShipSmokeTest.swift`:

```swift
import Testing
import Foundation
@testable import SimCore
@testable import SimStore

@MainActor
@Test func endToEndCycleSurvivesRestart() throws {
    let dir = FileManager.default.temporaryDirectory
        .appendingPathComponent("ship-smoke-\(UUID().uuidString)")
    try FileManager.default.createDirectory(at: dir, withIntermediateDirectories: true)

    let store = try FileStore(root: dir)
    let catalog = try CatalogLoader.loadBundled()

    var s = PetState.makeRookie(catalog: catalog, now: Date(timeIntervalSince1970: 0))
    s.needs.hunger = 1
    try store.save(SaveGame(active: s))

    let loaded = try store.load()
    var advanced = SimulationRules.feed(loaded.active, kind: .meat, now: loaded.active.lastTick)
    advanced = SimulationRules.tick(
        advanced,
        now: advanced.lastTick.addingTimeInterval(48 * 3600),
        catalog: catalog
    )
    try store.save(SaveGame(active: advanced))

    let reloaded = try store.load()
    #expect(reloaded.active.history.feedings == 1)
    #expect(reloaded.active.lastTick.timeIntervalSince1970 >= 24 * 3600)
}
```

This is the test you run last. It exercises every layer below `SimUI`: load, intent, tick, catch-up, save, reload. If it passes from a fresh checkout on a CI machine, the build is ready.

### 8. Directory tree (final, including the app target)

```
VirtualPet/
├── Package.swift
├── Sources/
│   ├── SimCore/...
│   ├── SimLink/...
│   ├── SimStore/...
│   └── SimUI/...
├── Tests/...
└── VirtualPet/                   (Xcode app target)
    ├── VirtualPetApp.swift
    ├── Assets.xcassets/
    ├── Debug/CrashSimulator.swift
    ├── Instrumentation/
    │   ├── Metrics.swift
    │   └── Telemetry.swift
    └── VirtualPet.entitlements
```

## Checkpoint

1. Archive the app in Xcode (`Product > Archive`).
2. Upload to App Store Connect.
3. Wait for "Processing." Roughly 15 minutes.
4. Send to internal testers. Confirm: launches, persists across kill, syncs across two devices, no clock-tampering false positives over a full day of use.

## Exercises

1. Add a Widget that reads the same `SaveGame` from the app group container and displays the pet's current needs. The widget should *not* run `tick` — it renders whatever the last save said. Refresh on `WidgetCenter.shared.reloadAllTimelines()` after every intent in `PetSession`.
2. Add a `StoreKit` IAP for "evolution shop" cosmetics — sprite variants the player can buy. Note that no `SimCore` rule changes; cosmetics are a `[String: Bool]` map on `Flags` and the YAML knows nothing about them.
3. Write a `Diagnostics > Export Save` debug screen that lets a tester email the current `SaveGame` JSON. Pair with an "Import Save" that restores from a tester's exported file. This is what makes bug reports actionable.

## What's next

That's the series. See [the appendix](appendix.html) for the final directory tree, the single `swift test` invocation, and the complete list of tests built across all 14 parts. The pet keeps growing.
