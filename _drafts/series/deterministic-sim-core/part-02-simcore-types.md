---
title: "Part 2 — SimCore foundations: the value-typed state tree"
date: 2026-05-17
series: deterministic-sim-core
part: 2
---

**Goal.** By the end of this part, you will have a complete, `Codable, Equatable`, value-typed `PetState` tree that compiles, round-trips through JSON, and is the only data model the rest of the series will ever mutate.

## Prerequisites

- Part 1 complete; `swift test` passes with four placeholder tests.
- Comfort with Swift `struct`, `enum`, `Codable`.

## Concepts

1. **State is a tree of values, not a graph of references.** `let snapshot = state` becomes a time-travel debugger. `==` becomes a "did anything change" check. `JSONEncoder` becomes the save format. None of this works with classes.
2. **`Mode` is an explicit enum, not a pile of booleans.** Exhaustive `switch` over `Mode` is the compiler helping you ship correctly.
3. **Every `last…At` and `next…At` is part of the state.** Dates that tell the simulation where it was when it was last awake travel with the save. They are not `UserDefaults`, not metadata, not a cache.

## Step-by-step build

### 1. The leaf types

Create `Sources/SimCore/Types/Identifiers.swift`:

```swift
import Foundation

public struct CreatureID: Hashable, Codable, Sendable, RawRepresentable {
    public let rawValue: UUID
    public init(rawValue: UUID) { self.rawValue = rawValue }
    public init() { self.rawValue = UUID() }
}

public struct SpeciesID: Hashable, Codable, Sendable, RawRepresentable {
    public let rawValue: String
    public init(rawValue: String) { self.rawValue = rawValue }
}

public struct BattleID: Hashable, Codable, Sendable, RawRepresentable {
    public let rawValue: UUID
    public init(rawValue: UUID) { self.rawValue = rawValue }
    public init() { self.rawValue = UUID() }
}
```

Wrapping `UUID` and `String` in distinct types stops you from passing a creature ID where a species ID was expected. The `RawRepresentable` conformance keeps the JSON cheap — IDs serialize as their underlying value, not as `{"rawValue": ...}`.

### 2. `Needs` and `Stats`

`Sources/SimCore/Types/Needs.swift`:

```swift
public struct Needs: Codable, Equatable, Sendable {
    public var hunger: Int      // 0...4, 0 = starving, 4 = full
    public var happiness: Int   // 0...4
    public var energy: Int      // 0...4
    public var cleanliness: Int // 0...4 (number of un-cleaned poops, inverted by UI)

    public init(hunger: Int = 4, happiness: Int = 4, energy: Int = 4, cleanliness: Int = 4) {
        self.hunger = hunger
        self.happiness = happiness
        self.energy = energy
        self.cleanliness = cleanliness
    }
}
```

`Sources/SimCore/Types/Stats.swift`:

```swift
public struct Stats: Codable, Equatable, Sendable {
    public var hp: Int
    public var attack: Int
    public var defense: Int
    public var speed: Int
    public var weight: Int

    public init(hp: Int = 10, attack: Int = 1, defense: Int = 1, speed: Int = 1, weight: Int = 5) {
        self.hp = hp
        self.attack = attack
        self.defense = defense
        self.speed = speed
        self.weight = weight
    }
}
```

These are the smallest meaningful subtrees. They have no behavior — every rule that mutates them lives elsewhere. This is what makes them easy to test in isolation later.

### 3. `History`

`Sources/SimCore/Types/History.swift`:

```swift
import Foundation

public struct History: Codable, Equatable, Sendable {
    public var feedings: Int
    public var cleanings: Int
    public var trainings: Int
    public var careMistakes: Int
    public var evolutions: [EvolutionRecord]
    public var bornAt: Date

    public init(
        feedings: Int = 0,
        cleanings: Int = 0,
        trainings: Int = 0,
        careMistakes: Int = 0,
        evolutions: [EvolutionRecord] = [],
        bornAt: Date
    ) {
        self.feedings = feedings
        self.cleanings = cleanings
        self.trainings = trainings
        self.careMistakes = careMistakes
        self.evolutions = evolutions
        self.bornAt = bornAt
    }
}

public struct EvolutionRecord: Codable, Equatable, Sendable {
    public var at: Date
    public var from: SpeciesID
    public var to: SpeciesID

    public init(at: Date, from: SpeciesID, to: SpeciesID) {
        self.at = at
        self.from = from
        self.to = to
    }
}
```

`History` is what `chooseEvolution` reads from in part 8. Storing it as counters plus an array of records means it serializes flat and `==` works without custom logic.

### 4. `Mode` — the explicit state machine

`Sources/SimCore/Types/Mode.swift`:

```swift
import Foundation

public enum Mode: Codable, Equatable, Sendable {
    case idle
    case alerting(reason: AlertReason)
    case waitingLights
    case sleeping(since: Date)
    case evolving(to: SpeciesID)
    case battling(BattleID)
    case dead
}

public enum AlertReason: String, Codable, Equatable, Sendable {
    case hungry
    case sad
    case dirty
    case tired
    case sick
}

public enum Stage: String, Codable, Equatable, Sendable {
    case egg
    case baby
    case child
    case rookie
    case champion
    case ultimate
    case mega
}
```

The associated values matter. `sleeping(since:)` carries the start time so wake conditions can be checked against `now`. `evolving(to:)` carries the destination so the UI can render the right animation without holding extra state.

### 5. `Flags`

`Sources/SimCore/Types/Flags.swift`:

```swift
import Foundation

public struct Flags: Codable, Equatable, Sendable {
    public var timeAnomaly: Bool
    public var evolutionSuppressedUntil: Date?
    public var hatched: Bool
    public var lightsOut: Bool

    public init(
        timeAnomaly: Bool = false,
        evolutionSuppressedUntil: Date? = nil,
        hatched: Bool = false,
        lightsOut: Bool = false
    ) {
        self.timeAnomaly = timeAnomaly
        self.evolutionSuppressedUntil = evolutionSuppressedUntil
        self.hatched = hatched
        self.lightsOut = lightsOut
    }
}
```

`Flags` is the bag for one-off booleans and timers that don't justify their own subtree. Anything more structured (like the schedule for the next poop) gets a real field on `PetState`.

### 6. `Species` — placeholder for now

The full `Species` arrives in part 7 when YAML config lands. For now, a minimal stub that lets the rest of the code reference it:

`Sources/SimCore/Types/Species.swift`:

```swift
import Foundation

public struct Species: Codable, Equatable, Sendable {
    public var id: SpeciesID
    public var stage: Stage
    public var baseStats: Stats
    public var hungerDecayInterval: TimeInterval
    public var happinessDecayInterval: TimeInterval
    public var sleepWindow: SleepWindow

    public init(
        id: SpeciesID,
        stage: Stage,
        baseStats: Stats,
        hungerDecayInterval: TimeInterval,
        happinessDecayInterval: TimeInterval,
        sleepWindow: SleepWindow
    ) {
        self.id = id
        self.stage = stage
        self.baseStats = baseStats
        self.hungerDecayInterval = hungerDecayInterval
        self.happinessDecayInterval = happinessDecayInterval
        self.sleepWindow = sleepWindow
    }
}

public struct SleepWindow: Codable, Equatable, Sendable {
    public var startHour: Int   // 0...23, local time
    public var endHour: Int     // 0...23, local time

    public init(startHour: Int, endHour: Int) {
        self.startHour = startHour
        self.endHour = endHour
    }
}
```

`hungerDecayInterval` lives on `Species` so different species can decay at different rates without an `if species == .x` ladder. Configuration-as-content, foreshadowed.

### 7. The PRNG placeholder

`PetState` references `SplitMix64` but we don't ship it until part 3. A one-line placeholder keeps the tree compiling:

`Sources/SimCore/Types/PRNGPlaceholder.swift`:

```swift
public struct SplitMix64: Codable, Equatable, Sendable {
    public var state: UInt64
    public init(seed: UInt64) { self.state = seed }
}
```

This will be replaced in part 3 with the full PRNG. The shape (one `UInt64`) is correct now; the `next()` method comes later.

### 8. `PetState` — the root

`Sources/SimCore/Types/PetState.swift`:

```swift
import Foundation

public struct PetState: Codable, Equatable, Sendable {
    public var id: CreatureID
    public var species: Species
    public var stage: Stage
    public var mode: Mode
    public var stats: Stats
    public var needs: Needs
    public var history: History
    public var flags: Flags
    public var rng: SplitMix64
    public var lastTick: Date
    public var lastHungerDecay: Date
    public var lastHappinessDecay: Date
    public var nextPoopAt: Date?

    public init(
        id: CreatureID,
        species: Species,
        stage: Stage,
        mode: Mode = .idle,
        stats: Stats,
        needs: Needs = Needs(),
        history: History,
        flags: Flags = Flags(),
        rng: SplitMix64,
        lastTick: Date,
        lastHungerDecay: Date,
        lastHappinessDecay: Date,
        nextPoopAt: Date? = nil
    ) {
        self.id = id
        self.species = species
        self.stage = stage
        self.mode = mode
        self.stats = stats
        self.needs = needs
        self.history = history
        self.flags = flags
        self.rng = rng
        self.lastTick = lastTick
        self.lastHungerDecay = lastHappinessDecay
        self.lastHappinessDecay = lastHappinessDecay
        self.nextPoopAt = nextPoopAt
    }
}
```

Spot the bug. Re-read the `init` body. We've already wired one of the "every `last…At` is load-bearing" fields incorrectly: `lastHungerDecay` is being assigned `lastHappinessDecay`. Fix it:

```swift
        self.lastHungerDecay = lastHungerDecay
        self.lastHappinessDecay = lastHappinessDecay
```

The kind of bug that's invisible in a class-based model with computed properties and trivially caught here because `PetState` is plain data and the initializer is the only place these fields are set.

### 9. A factory for tests

`Sources/SimCore/Types/PetState+Make.swift`:

```swift
import Foundation

extension PetState {
    public static func makeRookie(
        now: Date = Date(timeIntervalSince1970: 0),
        seed: UInt64 = 0xDEADBEEF
    ) -> PetState {
        let species = Species(
            id: SpeciesID(rawValue: "agumon_like"),
            stage: .rookie,
            baseStats: Stats(),
            hungerDecayInterval: 12 * 60,
            happinessDecayInterval: 20 * 60,
            sleepWindow: SleepWindow(startHour: 21, endHour: 7)
        )
        return PetState(
            id: CreatureID(),
            species: species,
            stage: .rookie,
            stats: species.baseStats,
            history: History(bornAt: now),
            rng: SplitMix64(seed: seed),
            lastTick: now,
            lastHungerDecay: now,
            lastHappinessDecay: now
        )
    }
}
```

Every test in the series starts from `PetState.makeRookie()`. Centralizing it here means schema changes touch one place, not 40.

### 10. Round-trip tests

`Tests/SimCoreTests/PetStateRoundTripTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

@Test func petStateRoundTripsThroughJSON() throws {
    let original = PetState.makeRookie()
    let data = try JSONEncoder().encode(original)
    let decoded = try JSONDecoder().decode(PetState.self, from: data)
    #expect(original == decoded)
}

@Test func snapshotEqualityIsValueIdentity() {
    let a = PetState.makeRookie(seed: 1)
    var b = a
    #expect(a == b)
    b.needs.hunger -= 1
    #expect(a != b)
    #expect(a.needs.hunger == 4)
}

@Test func modeEnumCarriesAssociatedValues() {
    let id = BattleID()
    let mode: Mode = .battling(id)
    if case .battling(let extracted) = mode {
        #expect(extracted == id)
    } else {
        Issue.record("Mode did not preserve associated value")
    }
}
```

These three are the load-bearing properties of the data model: round-trips cleanly, copies are independent, enum payloads survive.

### 11. Directory tree at end of part 2

```
VirtualPet/
├── Package.swift
├── Sources/
│   ├── SimCore/
│   │   ├── SimCore.swift
│   │   └── Types/
│   │       ├── Flags.swift
│   │       ├── History.swift
│   │       ├── Identifiers.swift
│   │       ├── Mode.swift
│   │       ├── Needs.swift
│   │       ├── PetState.swift
│   │       ├── PetState+Make.swift
│   │       ├── PRNGPlaceholder.swift
│   │       ├── Species.swift
│   │       └── Stats.swift
│   ├── SimLink/SimLink.swift
│   ├── SimStore/SimStore.swift
│   └── SimUI/SimUI.swift
└── Tests/
    ├── SimCoreTests/
    │   ├── PetStateRoundTripTests.swift
    │   └── SimCoreSmokeTests.swift
    ├── SimLinkTests/SimLinkSmokeTests.swift
    ├── SimStoreTests/SimStoreSmokeTests.swift
    └── SimUITests/SimUITests.swift
```

## Checkpoint

```sh
swift test
```

Expected: seven tests pass (four smoke tests from part 1, three new round-trip tests). If `petStateRoundTripsThroughJSON` fails, it's almost certainly because you missed the `lastHungerDecay = lastHungerDecay` correction.

## Exercises

1. Add a `Stats.totalPower` computed property (`attack + defense + speed`) and write a test for it. Verify it doesn't end up in the JSON output — computed properties shouldn't.
2. Make `Stage` `Comparable` so you can write `state.stage > .child`. Hint: conform to `Comparable` via the declared case order using `CaseIterable`.
3. Add a `weight: Double` field to `Needs`. Run `swift test`. Note which tests break and what the migration story looks like — this is the rehearsal for the `schemaVersion` work in part 9. Revert the change.

## What's next

Part 3 replaces the `SplitMix64` placeholder with the real PRNG and seats it inside the save. Once that lands, every "given the same seed, the same thing happens" claim in the essay becomes a checkable test — and we can start writing rules in part 5 that actually need randomness without losing reproducibility.
