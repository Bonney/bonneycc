---
title: "Part 10 — Testing strategy in depth"
date: 2026-05-17
series: deterministic-sim-core
part: 10
---

**Goal.** By the end of this part, you will have a five-layer test suite — unit, property, scenario, golden distribution, performance — each layer doing work the others cannot, all running in milliseconds because nothing imports SwiftUI.

## Prerequisites

- Parts 1–9 complete.
- `swift test` at fifty-three.

## Concepts

1. **Layers are about *what kind of bug* they catch, not what code they touch.** Unit tests catch local logic errors. Property tests catch invariant violations. Scenario tests catch composition errors. Golden tests catch balance regressions. Performance tests catch architectural drift.
2. **Every layer is cheaper because `SimCore` is pure.** No fixtures, no main actor, no waiting. The discipline that felt expensive in parts 2–4 is paying out here.
3. **One performance test, not many.** A budget on the full 24-hour catch-up. If it fails, somebody stopped batching and started iterating. That's it.

## Step-by-step build

### 1. Unit tests — already in place

Parts 5, 6, and 8 each shipped the six-shape test suite (interval, batch, floor, remainder, purity, integration). No new file. The pattern is the production unit-test layer.

### 2. Property tests — Swift Testing's parameterized tests

`swift-testing` supports parameterized `@Test` without an external property-testing library. The trick is to drive the test with a seed range:

`Tests/SimCoreTests/PropertyTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

@Test(arguments: 0..<200)
func tickPreservesNeedsBounds(seed: Int) {
    var s = PetState.makeRookie(seed: UInt64(seed))
    s.needs.hunger = Int.random(in: 0...4, using: &s.rng)
    s.needs.happiness = Int.random(in: 0...4, using: &s.rng)
    s.needs.cleanliness = Int.random(in: 0...4, using: &s.rng)
    let after = SimulationRules.tick(
        s, now: s.lastTick.addingTimeInterval(Double.random(in: 0..<86_400, using: &s.rng))
    )
    #expect((0...4).contains(after.needs.hunger))
    #expect((0...4).contains(after.needs.happiness))
    #expect((0...4).contains(after.needs.cleanliness))
}

@Test(arguments: 0..<200)
func tickIsDeterministicForFixedInputs(seed: Int) {
    let s = PetState.makeRookie(seed: UInt64(seed))
    let later = s.lastTick.addingTimeInterval(3600)
    let a = SimulationRules.tick(s, now: later)
    let b = SimulationRules.tick(s, now: later)
    #expect(a == b)
}

@Test(arguments: 0..<200)
func careMistakesNeverGoNegative(seed: Int) {
    var s = PetState.makeRookie(seed: UInt64(seed))
    for hour in 1...12 {
        let now = s.lastTick.addingTimeInterval(Double(hour) * 3600)
        s = SimulationRules.tick(s, now: now)
        #expect(s.history.careMistakes >= 0)
    }
}

@Test(arguments: 0..<100)
func evolutionNeverProducesUnknownSpecies(seed: Int) throws {
    let catalog = try CatalogLoader.loadBundled()
    let s = PetState.makeRookie(seed: UInt64(seed), catalog: catalog)
    var rng = s.rng
    if let pick = SimulationRules.chooseEvolution(
        from: s.species, history: s.history, needs: s.needs,
        now: s.history.bornAt.addingTimeInterval(48 * 3600 + 1),
        rng: &rng
    ) {
        #expect(catalog.species[pick] != nil)
    }
}
```

Each test runs 200 (or 100) times, once per seed. Failures report the failing seed by argument, so reproducing is instant.

### 3. Scenario tests — 24-hour care scripts

These run the simulation at full speed by passing `tick` a sequence of synthetic `now` values:

`Tests/SimCoreTests/ScenarioTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

private func runScenario(
    seed: UInt64,
    durationHours: Int,
    cadenceMinutes: Int,
    catalog: SpeciesCatalog,
    intervene: (inout PetState, Date) -> Void = { _, _ in }
) -> PetState {
    var s = PetState.makeRookie(seed: seed, catalog: catalog)
    let step = TimeInterval(cadenceMinutes) * 60
    let total = TimeInterval(durationHours) * 3600
    var t: TimeInterval = 0
    while t < total {
        t += step
        let now = s.lastTick.addingTimeInterval(step)
        intervene(&s, now)
        s = SimulationRules.tick(s, now: now, catalog: catalog)
    }
    return s
}

@Test func neglectedPetEndsInPoorShape() throws {
    let catalog = try CatalogLoader.loadBundled()
    let after = runScenario(seed: 1, durationHours: 18, cadenceMinutes: 5, catalog: catalog)
    #expect(after.needs.hunger == 0)
    #expect(after.needs.happiness == 0)
    #expect(after.history.careMistakes > 0)
}

@Test func wellCaredForPetMakesItThroughDay() throws {
    let catalog = try CatalogLoader.loadBundled()
    let after = runScenario(
        seed: 1, durationHours: 18, cadenceMinutes: 5, catalog: catalog
    ) { state, now in
        // Feed every 4 hours (when needs.hunger drops to 1) and clean immediately.
        if state.needs.hunger <= 1 { state.needs.hunger = 4; state.history.feedings += 1 }
        if state.needs.cleanliness < 4 {
            state.history.cleanings += (4 - state.needs.cleanliness)
            state.needs.cleanliness = 4
        }
    }
    #expect(after.needs.hunger >= 1)
    #expect(after.history.feedings > 0)
    #expect(after.history.careMistakes < 3)
}

@Test func evolutionFiresAfterMinAgeUnderGoodCare() throws {
    let catalog = try CatalogLoader.loadBundled()
    let after = runScenario(
        seed: 1, durationHours: 60, cadenceMinutes: 15, catalog: catalog
    ) { state, _ in
        state.needs.hunger = 4
        state.needs.cleanliness = 4
        state.needs.happiness = 4
    }
    #expect(after.history.evolutions.count >= 1)
    #expect(after.species.stage == .champion)
}
```

Scenario tests are the layer that catches composition bugs — "hunger decays correctly, sleep starts correctly, but together they make the pet immortal" is the kind of bug only a scenario test can find.

### 4. Golden distribution test — already in part 8

`evolutionDistributionMatchesGolden` is the golden test. Add a second one here for poop scheduling — to confirm the catalog change rebalances cleanly:

`Tests/SimCoreTests/PoopDistributionGoldenTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

@Test func poopDelayDistributionIsUniformBetweenBounds() throws {
    let catalog = try CatalogLoader.loadBundled()
    var s = PetState.makeRookie(seed: 0xFEED, catalog: catalog)
    let min = s.species.poopMinDelay
    let max = s.species.poopMaxDelay
    let runs = 10_000
    let bucketCount = 10
    let bucketSize = (max - min) / Double(bucketCount)
    var hist = Array(repeating: 0, count: bucketCount)

    for _ in 0..<runs {
        let next = SimulationRules.schedulePoop(after: s.lastTick, species: s.species, rng: &s.rng)
        let delay = next.timeIntervalSince(s.lastTick)
        let bucket = min == max ? 0 : Swift.min(bucketCount - 1, Int((delay - min) / bucketSize))
        hist[bucket] += 1
    }

    let expectedPerBucket = Double(runs) / Double(bucketCount)
    for count in hist {
        let drift = abs(Double(count) - expectedPerBucket) / expectedPerBucket
        #expect(drift < 0.15)
    }
}
```

The 15% drift tolerance is generous and correct. Tighter and you flake on a fresh seed; looser and a real distribution bug slips through.

### 5. The single performance test

`Tests/SimCoreTests/PerformanceTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

@Test func twentyFourHourCatchUpIsCheap() throws {
    let catalog = try CatalogLoader.loadBundled()
    let s = PetState.makeRookie(seed: 1, catalog: catalog)

    let start = Date()
    let after = SimulationRules.tick(
        s,
        now: s.lastTick.addingTimeInterval(24 * 3600),
        catalog: catalog
    )
    let elapsed = Date().timeIntervalSince(start)

    // Budget: 50 ms. If this fails, something started iterating per-second.
    #expect(elapsed < 0.050)
    #expect(after.lastTick.timeIntervalSince(s.lastTick) == 24 * 3600)
}
```

One test. One budget. If this fails, the regression is architectural — someone replaced batched cadence math with a loop. That's the only failure mode worth budgeting.

### 6. The hygiene tests we already wrote

`PRNGHygieneTests.swift` (part 3) is the determinism-discipline test. Add one more in this part — no SwiftUI imports in `SimCore` or `SimStore`:

`Tests/SimCoreTests/ImportHygieneTests.swift`:

```swift
import Testing
import Foundation

@Test func simCoreDoesNotImportSwiftUI() throws {
    try assertNoImport("SwiftUI", in: "Sources/SimCore")
}

@Test func simStoreDoesNotImportSwiftUI() throws {
    try assertNoImport("SwiftUI", in: "Sources/SimStore")
}

@Test func simLinkDoesNotImportSwiftUI() throws {
    try assertNoImport("SwiftUI", in: "Sources/SimLink")
}

private func assertNoImport(_ module: String, in path: String) throws {
    let here = URL(fileURLWithPath: #filePath)
    let target = here
        .deletingLastPathComponent()
        .deletingLastPathComponent()
        .deletingLastPathComponent()
        .appendingPathComponent(path)
    guard FileManager.default.fileExists(atPath: target.path) else { return }
    let enumerator = FileManager.default.enumerator(at: target, includingPropertiesForKeys: nil)!
    for case let url as URL in enumerator where url.pathExtension == "swift" {
        let src = try String(contentsOf: url, encoding: .utf8)
        let lines = src.split(whereSeparator: \.isNewline)
        for line in lines {
            let trimmed = line.trimmingCharacters(in: .whitespaces)
            if trimmed.hasPrefix("import \(module)") {
                Issue.record("\(url.lastPathComponent) imports \(module)")
            }
        }
    }
}
```

This catches the regression where someone, in a hurry, adds `import SwiftUI` to a `SimCore` file because they want a `Color` type. (Use `Codable` strings for colors. Or move the file.)

### 7. CI invocation

A repo-root `Makefile` to make CI consistent:

```make
.PHONY: test build clean perf

test:
	swift test --parallel

build:
	swift build

perf:
	swift test --filter PerformanceTests

clean:
	swift package clean
	rm -rf .build .swiftpm
```

`--parallel` is significant: because no test imports SwiftUI or touches a shared `Store`, every test in `SimCoreTests` is parallel-safe. The suite runs in roughly the time the slowest single test takes.

### 8. Directory tree (tests)

```
Tests/SimCoreTests/
├── CatalogLoaderTests.swift
├── CatchUpHungerTests.swift
├── EvolutionChooserTests.swift
├── EvolutionGoldenDistributionTests.swift
├── HappinessDecayTests.swift
├── HungerDecayTests.swift
├── ImportHygieneTests.swift
├── PerformanceTests.swift
├── PetStateRoundTripTests.swift
├── PoopDistributionGoldenTests.swift
├── PoopScheduleTests.swift
├── PRNGDeterminismTests.swift
├── PRNGHygieneTests.swift
├── PRNGSerializationTests.swift
├── PropertyTests.swift
├── ScenarioTests.swift
├── SimCoreSmokeTests.swift
├── SleepWindowTests.swift
└── TickContractTests.swift
```

## Checkpoint

```sh
make test
```

Expected: the new property tests run 200×4 + 100 = 900 parametric invocations, plus the three scenario tests, plus the golden distribution test, plus the performance test, plus the three import-hygiene tests. All in well under 5 seconds on a modern machine. Total assertions across the suite: north of a thousand.

## Exercises

1. Add a property test that verifies `tick` is idempotent under zero elapsed time: for any state and any `now == state.lastTick`, `tick(state, now: now) == state`.
2. Add a scenario test that runs *backwards* — starting from a fully-decayed pet, intervene heavily, confirm it recovers to mode `.idle`. Useful for confirming that intent functions (`feed`, `clean`) compose under `tick`.
3. Drop the performance budget from 50 ms to 5 ms. Watch which subsystem trips it first. Decide whether to optimize it or relax the budget. Don't ship at 5 ms — but the exercise of seeing what the budget catches is valuable.

## What's next

Part 11 finally allows SwiftUI in. We'll write the `PetSession` adapter (`@Observable`, `@MainActor`), wire the `.task`-driven tick pump, expose intent methods, and write the smallest possible SwiftUI views that exercise the core. This is the part the essay called out as the *only* file that has to change when SwiftUI's lifecycle APIs change again next WWDC.
