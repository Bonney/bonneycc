---
title: "Part 11 — SimUI: the @Observable adapter and the smallest views"
date: 2026-05-17
series: deterministic-sim-core
part: 11
---

**Goal.** By the end of this part, you will have a `PetSession` adapter that owns `PetState`, exposes intent methods, pumps `tick` from a `.task` modifier, and feeds the smallest possible SwiftUI views that exercise feeding, cleaning, and rendering the current needs.

## Prerequisites

- Parts 1–10 complete.
- An iOS Simulator or a Mac you can run a SwiftUI preview on.

## Concepts

1. **There is exactly one bridge.** `PetSession` is the only file that touches both `SimCore`/`SimStore` and SwiftUI. Everything else in `SimUI` is leaf views.
2. **`@MainActor` belongs on the adapter, not the rules.** Views run on the main actor. The adapter is `@MainActor` because views call its methods directly. The rules are not — they remain `Sendable` value-typed functions that don't care which actor invokes them.
3. **`.task` is the tick pump.** SwiftUI's `.task` modifier runs an async closure tied to the view's lifetime. It's the right place for a 1 Hz loop, and the wrong place to put rules.
4. **Intents are methods on the adapter, not bindings on the view.** `session.feed(.meat)` is one line at the call site, three lines on the adapter, and zero lines in `SimCore`.

## Step-by-step build

### 1. Intent functions in `SimCore`

Before the adapter, the rules need intent entry points. Create `Sources/SimCore/Rules/Intents.swift`:

```swift
import Foundation

public enum FoodKind: String, Codable, Sendable {
    case meat
    case veggie
}

extension SimulationRules {
    public static func feed(
        _ state: PetState, kind: FoodKind, now: Date
    ) -> PetState {
        guard case .idle = state.mode else { return state }
        var s = state
        let bonus = (kind == .meat) ? 2 : 1
        s.needs.hunger = min(4, s.needs.hunger + bonus)
        s.history.feedings += 1
        s.lastTick = now
        return s
    }

    public static func clean(_ state: PetState, now: Date) -> PetState {
        guard case .idle = state.mode else { return state }
        var s = state
        if s.needs.cleanliness < 4 {
            s.history.cleanings += (4 - s.needs.cleanliness)
            s.needs.cleanliness = 4
        }
        s.lastTick = now
        return s
    }

    public static func train(_ state: PetState, now: Date) -> PetState {
        guard case .idle = state.mode else { return state }
        var s = state
        s.history.trainings += 1
        s.needs.happiness = max(0, s.needs.happiness - 1)
        s.lastTick = now
        return s
    }
}
```

These follow the same shape as decay rules: pure, take `now`, return new state. The view layer calls them and never touches the state directly. Add a small smoke test for each in `Tests/SimCoreTests/IntentsTests.swift` — by now the test shape is automatic.

### 2. The `PetSession` adapter

Create `Sources/SimUI/Session/PetSession.swift`:

```swift
import Foundation
import Observation
import SimCore
import SimStore

@MainActor
@Observable
public final class PetSession {
    public private(set) var state: PetState
    public let catalog: SpeciesCatalog
    private let autosave: Autosave

    public init(store: any Store, catalog: SpeciesCatalog) throws {
        self.catalog = catalog
        self.autosave = Autosave(store)
        if let save = try? store.load() {
            self.state = save.active
        } else {
            self.state = PetState.makeRookie(now: .now, catalog: catalog)
            try autosave.flush(now: .now)
        }
    }

    public func run() async {
        while !Task.isCancelled {
            state = SimulationRules.tick(state, now: .now, catalog: catalog)
            try? autosave.write(state, now: .now)
            try? await Task.sleep(for: .seconds(1))
        }
        try? autosave.flush(now: .now)
    }

    public func feed(_ kind: FoodKind) {
        state = SimulationRules.feed(state, kind: kind, now: .now)
        try? autosave.write(state, now: .now)
    }

    public func clean() {
        state = SimulationRules.clean(state, now: .now)
        try? autosave.write(state, now: .now)
    }

    public func train() {
        state = SimulationRules.train(state, now: .now)
        try? autosave.write(state, now: .now)
    }

    public func flush() {
        try? autosave.flush(now: .now)
    }
}
```

Every line here is structural, not incidental:

- `@MainActor` because SwiftUI views call these methods directly.
- `@Observable` because that's how SwiftUI sees changes to `state`.
- `Date.now` is read here — this is the *only* place in `SimUI` that reads the clock. `SimCore` never sees it.
- `autosave.write` after every intent. `autosave.flush` on graceful shutdown.
- `run()` is the tick pump; it cancels cleanly when the view goes away.

### 3. The status bar — a leaf view

Create `Sources/SimUI/Views/NeedsView.swift`:

```swift
import SwiftUI
import SimCore

public struct NeedsView: View {
    public let needs: Needs

    public init(needs: Needs) { self.needs = needs }

    public var body: some View {
        HStack(spacing: 24) {
            label("Hunger", value: needs.hunger)
            label("Happy", value: needs.happiness)
            label("Clean", value: needs.cleanliness)
            label("Energy", value: needs.energy)
        }
        .font(.system(.body, design: .monospaced))
    }

    private func label(_ name: String, value: Int) -> some View {
        VStack(spacing: 2) {
            Text(name)
            Text(String(repeating: "■", count: value) + String(repeating: "□", count: 4 - value))
        }
    }
}
```

Leaf views consume `SimCore` types directly. They do not see `PetSession`. This means previews are free: pass a literal `Needs(hunger: 2, happiness: 3, ...)`, get a rendered view, no adapter, no store.

### 4. The sprite — placeholder

Create `Sources/SimUI/Views/SpriteView.swift`:

```swift
import SwiftUI
import SimCore

public struct SpriteView: View {
    public let species: Species
    public let stage: Stage
    public let mode: Mode

    public init(species: Species, stage: Stage, mode: Mode) {
        self.species = species
        self.stage = stage
        self.mode = mode
    }

    public var body: some View {
        ZStack {
            RoundedRectangle(cornerRadius: 12)
                .fill(.gray.opacity(0.15))
                .frame(width: 128, height: 128)
            Text(face)
                .font(.system(size: 64))
        }
    }

    private var face: String {
        if case .sleeping = mode { return "💤" }
        if case .dead = mode { return "👻" }
        switch stage {
        case .egg, .baby: return "🥚"
        case .child:      return "🐣"
        case .rookie:     return "🦖"
        case .champion:   return "🐲"
        case .ultimate, .mega: return "🐉"
        }
    }
}
```

Emoji as placeholder art is the right move for this tutorial. Shipping the app means swapping in 1-bit pixel sprites by replacing this one view.

### 5. The action bar

Create `Sources/SimUI/Views/ActionBar.swift`:

```swift
import SwiftUI

public struct ActionBar: View {
    public let onFeed: () -> Void
    public let onClean: () -> Void
    public let onTrain: () -> Void

    public init(
        onFeed: @escaping () -> Void,
        onClean: @escaping () -> Void,
        onTrain: @escaping () -> Void
    ) {
        self.onFeed = onFeed
        self.onClean = onClean
        self.onTrain = onTrain
    }

    public var body: some View {
        HStack(spacing: 16) {
            Button("Feed",  action: onFeed)
            Button("Clean", action: onClean)
            Button("Train", action: onTrain)
        }
        .buttonStyle(.borderedProminent)
    }
}
```

The action bar takes closures, not a session reference. That keeps it trivially previewable and testable, and it means a future split into "Feed → meat/veggie" submenu does not require threading more state through.

### 6. The screen that wires everything together

Create `Sources/SimUI/Views/PetView.swift`:

```swift
import SwiftUI
import SimCore

public struct PetView: View {
    @State private var session: PetSession

    public init(session: PetSession) {
        _session = State(initialValue: session)
    }

    public var body: some View {
        VStack(spacing: 24) {
            SpriteView(
                species: session.state.species,
                stage:   session.state.stage,
                mode:    session.state.mode
            )
            NeedsView(needs: session.state.needs)
            ActionBar(
                onFeed:  { session.feed(.meat) },
                onClean: session.clean,
                onTrain: session.train
            )
            Text(modeLabel)
                .font(.caption)
                .foregroundStyle(.secondary)
        }
        .padding()
        .task { await session.run() }
        .onDisappear { session.flush() }
    }

    private var modeLabel: String {
        switch session.state.mode {
        case .idle: "idle"
        case .alerting(let r): "alert: \(r.rawValue)"
        case .waitingLights: "waiting for lights out"
        case .sleeping: "sleeping"
        case .evolving(let to): "evolving → \(to.rawValue)"
        case .battling: "battling"
        case .dead: "dead"
        }
    }
}
```

This view is the entire app, modulo navigation. It's exactly what the essay promised: the `.task` modifier owns the tick pump, the adapter owns the state, the leaf views render and dispatch intents.

### 7. A unit test for the adapter

Adapter testing on the main actor:

`Tests/SimUITests/PetSessionTests.swift`:

```swift
import Testing
import Foundation
@testable import SimUI
@testable import SimCore
@testable import SimStore

@MainActor
@Test func adapterAppliesFeedIntent() throws {
    let dir = FileManager.default.temporaryDirectory
        .appendingPathComponent(UUID().uuidString)
    try FileManager.default.createDirectory(at: dir, withIntermediateDirectories: true)
    let store = try FileStore(root: dir)
    let catalog = try CatalogLoader.loadBundled()
    let session = try PetSession(store: store, catalog: catalog)

    var initial = session.state
    initial.needs.hunger = 1
    try store.save(SaveGame(active: initial))
    let session2 = try PetSession(store: store, catalog: catalog)
    #expect(session2.state.needs.hunger == 1)
    session2.feed(.meat)
    #expect(session2.state.needs.hunger == 3)
}

@MainActor
@Test func adapterReloadsExistingSave() throws {
    let dir = FileManager.default.temporaryDirectory
        .appendingPathComponent(UUID().uuidString)
    try FileManager.default.createDirectory(at: dir, withIntermediateDirectories: true)
    let store = try FileStore(root: dir)
    let catalog = try CatalogLoader.loadBundled()
    let s = try PetSession(store: store, catalog: catalog)
    s.feed(.meat)
    let stateA = s.state
    s.flush()
    let s2 = try PetSession(store: store, catalog: catalog)
    #expect(s2.state == stateA)
}
```

These confirm the adapter integrates `SimCore` and `SimStore` correctly. They do not import SwiftUI — the adapter happens to be `@MainActor`, but it's testable without instantiating a view.

### 8. Directory tree

```
Sources/SimUI/
├── SimUI.swift
├── Session/
│   └── PetSession.swift
└── Views/
    ├── ActionBar.swift
    ├── NeedsView.swift
    ├── PetView.swift
    └── SpriteView.swift
```

## Checkpoint

```sh
swift test
```

Expected: the test count crosses sixty (depending on how many parametric runs you ran), and the new `PetSessionTests` pass. To see the UI, embed `PetView` in an app target (one-time setup, see part 14) and run it in the simulator. Press Feed; hunger goes from 1 to 3. Quit the app. Relaunch. Hunger is still 3.

## Exercises

1. Add a `BackgroundTickModifier: ViewModifier` that calls `session.flush()` on `scenePhase` changes to `.background`. Wire it onto `PetView`. Confirm via test that backgrounding flushes pending writes.
2. Add a `previewSession()` static on `PetSession` that constructs a session backed by an `InMemoryStore` (write one — it conforms to `Store` and keeps `SaveGame` in a `var`). Use it in `#Preview` blocks on every leaf view.
3. Move the `Text(modeLabel)` line into its own `ModeBadge` view that consumes `Mode` directly. Add a preview for every `Mode` case. Use this to spot which modes will need real art and which won't.

## What's next

Part 12 introduces `SimLink` — the layer that handles a second device. We'll build a deterministic two-device battle: each side broadcasts a 64-bit seed, the two sides XOR them, run the same `SimCore` battle function in lockstep, and after each volley exchange a 64-bit state hash. If the hashes disagree, somebody cheated. The transport is MultipeerConnectivity; the rules are pure `SimCore`.
