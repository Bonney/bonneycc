---
title: "Part 7 — Config as content: the YAML schema"
date: 2026-05-17
series: deterministic-sim-core
part: 7
---

**Goal.** By the end of this part, every balance number in `SimCore` lives in a YAML file under `Resources/`, parsed at boot into a `SpeciesCatalog`, with the existing rules consuming the parsed values instead of literals.

## Prerequisites

- Parts 1–6 complete.
- `swift test` at thirty-seven.

## Concepts

1. **Code and content separate.** Rules belong in Swift. Numbers belong in YAML. Once anyone other than you is playing the game, the rebalance loop has to be "edit text, ship," not "edit Swift, build, ship."
2. **YAML parses *to* Swift types, not *as* Swift types.** A `Decodable` `RawCatalog` deserializes from the YAML; a separate `SpeciesCatalog` is what the rules consume. Boot-time validation happens between the two.
3. **The catalog is read once, kept on `PetState.species`.** Rules never re-read YAML mid-game. The catalog is a value, like everything else.

## Step-by-step build

### 1. Add the YAML dependency

Update `Package.swift` (entire file):

```swift
// swift-tools-version:6.0
import PackageDescription

let package = Package(
    name: "VirtualPet",
    platforms: [.iOS(.v18), .macOS(.v15)],
    products: [
        .library(name: "SimCore",  targets: ["SimCore"]),
        .library(name: "SimLink",  targets: ["SimLink"]),
        .library(name: "SimStore", targets: ["SimStore"]),
        .library(name: "SimUI",    targets: ["SimUI"]),
    ],
    dependencies: [
        .package(url: "https://github.com/jpsim/Yams.git", from: "5.1.0"),
    ],
    targets: [
        .target(
            name: "SimCore",
            dependencies: [.product(name: "Yams", package: "Yams")],
            resources: [.process("Resources")]
        ),
        .target(name: "SimLink",  dependencies: ["SimCore"]),
        .target(name: "SimStore", dependencies: ["SimCore"]),
        .target(name: "SimUI",    dependencies: ["SimCore", "SimLink", "SimStore"]),

        .testTarget(name: "SimCoreTests",  dependencies: ["SimCore"]),
        .testTarget(name: "SimLinkTests",  dependencies: ["SimLink"]),
        .testTarget(name: "SimStoreTests", dependencies: ["SimStore"]),
        .testTarget(name: "SimUITests",    dependencies: ["SimUI"]),
    ]
)
```

Yams is the only dependency `SimCore` will ever take. It's pure Swift, compiles on Linux, has no system requirements. If you want zero dependencies, write a JSON catalog instead — the rest of this part works the same.

### 2. Create the YAML file

`Sources/SimCore/Resources/species.yaml`:

```yaml
defaults:
  hungerDecayInterval: 720       # 12 minutes
  happinessDecayInterval: 1200   # 20 minutes
  poopMinDelay: 1200             # 20 minutes
  poopMaxDelay: 5400             # 90 minutes
  sleepWindow:
    startHour: 21
    endHour: 7

species:
  agumon_like:
    stage: rookie
    baseStats: { hp: 12, attack: 3, defense: 2, speed: 2, weight: 5 }
    evolution:
      minAge: 172800  # 48 hours
      candidates:
        - to: greymon_like
          weight: 0.6
          modifiers:
            - kind: careMistakes
              buckets: [0, 1, 3, 9]
              multipliers: [1.3, 1.0, 0.8, 0.3]
        - to: tyrano_like
          weight: 0.4
          modifiers:
            - kind: trainings
              thresholds: [10, 30]
              multipliers: [0.8, 1.2, 1.4]
  greymon_like:
    stage: champion
    baseStats: { hp: 30, attack: 8, defense: 5, speed: 4, weight: 18 }
    evolution: null
  tyrano_like:
    stage: champion
    baseStats: { hp: 28, attack: 10, defense: 4, speed: 3, weight: 22 }
    evolution: null
```

The schema mirrors the essay. `defaults` exists so individual species can override only the fields they care about. `evolution: null` means "this species does not evolve" — explicit terminator rather than missing key.

### 3. The raw decoded shape

Create `Sources/SimCore/Config/RawCatalog.swift`:

```swift
import Foundation

struct RawCatalog: Decodable {
    var defaults: RawDefaults
    var species: [String: RawSpecies]
}

struct RawDefaults: Decodable {
    var hungerDecayInterval: TimeInterval
    var happinessDecayInterval: TimeInterval
    var poopMinDelay: TimeInterval
    var poopMaxDelay: TimeInterval
    var sleepWindow: SleepWindow
}

struct RawSpecies: Decodable {
    var stage: Stage
    var baseStats: Stats
    var evolution: RawEvolution?
    var hungerDecayInterval: TimeInterval?
    var happinessDecayInterval: TimeInterval?
    var poopMinDelay: TimeInterval?
    var poopMaxDelay: TimeInterval?
    var sleepWindow: SleepWindow?
}

struct RawEvolution: Decodable {
    var minAge: TimeInterval
    var candidates: [RawCandidate]
}

struct RawCandidate: Decodable {
    var to: String
    var weight: Double
    var modifiers: [RawModifier]
}

struct RawModifier: Decodable {
    var kind: String
    var buckets: [Int]?
    var multipliers: [Double]
    var thresholds: [Int]?
}
```

The "raw" types match the YAML one-for-one. They're internal — the rest of `SimCore` does not see them. This is the firewall between "what the file looks like" and "what the code wants."

### 4. The cooked types

Update `Sources/SimCore/Types/Species.swift` (entire file):

```swift
import Foundation

public struct Species: Codable, Equatable, Sendable {
    public var id: SpeciesID
    public var stage: Stage
    public var baseStats: Stats
    public var hungerDecayInterval: TimeInterval
    public var happinessDecayInterval: TimeInterval
    public var poopMinDelay: TimeInterval
    public var poopMaxDelay: TimeInterval
    public var sleepWindow: SleepWindow
    public var growth: Growth?

    public init(
        id: SpeciesID,
        stage: Stage,
        baseStats: Stats,
        hungerDecayInterval: TimeInterval,
        happinessDecayInterval: TimeInterval,
        poopMinDelay: TimeInterval,
        poopMaxDelay: TimeInterval,
        sleepWindow: SleepWindow,
        growth: Growth? = nil
    ) {
        self.id = id
        self.stage = stage
        self.baseStats = baseStats
        self.hungerDecayInterval = hungerDecayInterval
        self.happinessDecayInterval = happinessDecayInterval
        self.poopMinDelay = poopMinDelay
        self.poopMaxDelay = poopMaxDelay
        self.sleepWindow = sleepWindow
        self.growth = growth
    }
}

public struct SleepWindow: Codable, Equatable, Sendable {
    public var startHour: Int
    public var endHour: Int

    public init(startHour: Int, endHour: Int) {
        self.startHour = startHour
        self.endHour = endHour
    }
}

public struct Growth: Codable, Equatable, Sendable {
    public var minAge: TimeInterval
    public var candidates: [EvolutionCandidate]

    public init(minAge: TimeInterval, candidates: [EvolutionCandidate]) {
        self.minAge = minAge
        self.candidates = candidates
    }
}

public struct EvolutionCandidate: Codable, Equatable, Sendable {
    public var to: SpeciesID
    public var weight: Double
    public var modifiers: [EvolutionModifier]

    public init(to: SpeciesID, weight: Double, modifiers: [EvolutionModifier]) {
        self.to = to
        self.weight = weight
        self.modifiers = modifiers
    }
}

public enum EvolutionModifier: Codable, Equatable, Sendable {
    case careMistakes(buckets: [Int], multipliers: [Double])
    case trainings(thresholds: [Int], multipliers: [Double])
}
```

`EvolutionModifier` as an enum (rather than a struct with a `kind` string) is the payoff: rules in part 8 will `switch` over it, and any new modifier type is a compiler error in every rule that has to handle it.

### 5. The catalog and loader

Create `Sources/SimCore/Config/SpeciesCatalog.swift`:

```swift
import Foundation

public struct SpeciesCatalog: Sendable {
    public let species: [SpeciesID: Species]

    public init(species: [SpeciesID: Species]) {
        self.species = species
    }

    public func require(_ id: SpeciesID) -> Species {
        guard let s = species[id] else {
            preconditionFailure("Species not in catalog: \(id.rawValue)")
        }
        return s
    }
}

public enum CatalogLoadError: Error {
    case fileNotFound
    case parseError(String)
    case unknownEvolutionKind(String)
    case shapeMismatch(String)
}
```

`require(_:)` is a `preconditionFailure` because referencing an unknown species at runtime is a content bug, not a recoverable error. Catalogs are loaded once at boot.

### 6. The boot-time loader

Create `Sources/SimCore/Config/Loader.swift`:

```swift
import Foundation
import Yams

public enum CatalogLoader {
    public static func loadBundled() throws -> SpeciesCatalog {
        guard let url = Bundle.module.url(forResource: "species", withExtension: "yaml") else {
            throw CatalogLoadError.fileNotFound
        }
        let text = try String(contentsOf: url, encoding: .utf8)
        return try load(yaml: text)
    }

    public static func load(yaml: String) throws -> SpeciesCatalog {
        let raw: RawCatalog
        do {
            raw = try YAMLDecoder().decode(RawCatalog.self, from: yaml)
        } catch {
            throw CatalogLoadError.parseError("\(error)")
        }

        var out: [SpeciesID: Species] = [:]
        for (idString, rawSpec) in raw.species {
            let id = SpeciesID(rawValue: idString)
            out[id] = Species(
                id: id,
                stage: rawSpec.stage,
                baseStats: rawSpec.baseStats,
                hungerDecayInterval: rawSpec.hungerDecayInterval
                    ?? raw.defaults.hungerDecayInterval,
                happinessDecayInterval: rawSpec.happinessDecayInterval
                    ?? raw.defaults.happinessDecayInterval,
                poopMinDelay: rawSpec.poopMinDelay ?? raw.defaults.poopMinDelay,
                poopMaxDelay: rawSpec.poopMaxDelay ?? raw.defaults.poopMaxDelay,
                sleepWindow: rawSpec.sleepWindow ?? raw.defaults.sleepWindow,
                growth: try rawSpec.evolution.map { try cook($0) }
            )
        }
        return SpeciesCatalog(species: out)
    }

    private static func cook(_ raw: RawEvolution) throws -> Growth {
        let candidates: [EvolutionCandidate] = try raw.candidates.map { c in
            let mods: [EvolutionModifier] = try c.modifiers.map { m in
                switch m.kind {
                case "careMistakes":
                    guard let buckets = m.buckets else {
                        throw CatalogLoadError.shapeMismatch("careMistakes requires buckets")
                    }
                    return .careMistakes(buckets: buckets, multipliers: m.multipliers)
                case "trainings":
                    guard let thresholds = m.thresholds else {
                        throw CatalogLoadError.shapeMismatch("trainings requires thresholds")
                    }
                    return .trainings(thresholds: thresholds, multipliers: m.multipliers)
                default:
                    throw CatalogLoadError.unknownEvolutionKind(m.kind)
                }
            }
            return EvolutionCandidate(
                to: SpeciesID(rawValue: c.to),
                weight: c.weight,
                modifiers: mods
            )
        }
        return Growth(minAge: raw.minAge, candidates: candidates)
    }
}
```

This is the only place in the codebase that knows about the YAML. Errors are thrown here and surface at boot, not mid-game.

### 7. Update `PetState+Make` to consume the catalog

`Sources/SimCore/Types/PetState+Make.swift` (entire file):

```swift
import Foundation

extension PetState {
    public static func makeRookie(
        now: Date = Date(timeIntervalSince1970: 0),
        seed: UInt64 = 0xDEADBEEF,
        catalog: SpeciesCatalog? = nil
    ) -> PetState {
        let species: Species
        if let catalog {
            species = catalog.require(SpeciesID(rawValue: "agumon_like"))
        } else {
            species = Species(
                id: SpeciesID(rawValue: "agumon_like"),
                stage: .rookie,
                baseStats: Stats(),
                hungerDecayInterval: 12 * 60,
                happinessDecayInterval: 20 * 60,
                poopMinDelay: 20 * 60,
                poopMaxDelay: 90 * 60,
                sleepWindow: SleepWindow(startHour: 21, endHour: 7),
                growth: nil
            )
        }
        return PetState(
            id: CreatureID(),
            species: species,
            stage: species.stage,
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

The fallback (no catalog supplied) keeps every existing test from part 5 and part 6 running unchanged. Tests that *want* to exercise the catalog opt in by passing one.

### 8. Update the rules that referenced module constants

`Sources/SimCore/Rules/Poop.swift` (entire file):

```swift
import Foundation

extension SimulationRules {
    public static func advancePoopSchedule(
        _ state: PetState,
        now: Date,
        rng: inout SplitMix64
    ) -> PetState {
        var s = state

        if s.nextPoopAt == nil {
            s.nextPoopAt = schedulePoop(after: now, species: s.species, rng: &rng)
        }

        while let due = s.nextPoopAt, due <= now {
            s.needs.cleanliness = max(0, s.needs.cleanliness - 1)
            s.nextPoopAt = schedulePoop(after: due, species: s.species, rng: &rng)
            if s.needs.cleanliness == 0 {
                s.history.careMistakes += 1
            }
        }
        return s
    }

    static func schedulePoop(
        after t: Date,
        species: Species,
        rng: inout SplitMix64
    ) -> Date {
        let span = species.poopMaxDelay - species.poopMinDelay
        let offset = Double.random(in: 0..<span, using: &rng) + species.poopMinDelay
        return t.addingTimeInterval(offset)
    }
}
```

The constants are gone. Every later test that wanted to override poop timing now does it by passing a species with different fields, not by editing module-level globals.

### 9. The catalog-loading test

`Tests/SimCoreTests/CatalogLoaderTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

@Test func loadsBundledCatalogWithoutThrowing() throws {
    let catalog = try CatalogLoader.loadBundled()
    #expect(catalog.species[SpeciesID(rawValue: "agumon_like")] != nil)
    #expect(catalog.species[SpeciesID(rawValue: "greymon_like")] != nil)
}

@Test func defaultsApplyWhenSpeciesOmitsField() throws {
    let catalog = try CatalogLoader.loadBundled()
    let agu = catalog.require(SpeciesID(rawValue: "agumon_like"))
    #expect(agu.hungerDecayInterval == 720)
    #expect(agu.sleepWindow.startHour == 21)
}

@Test func evolutionCandidatesCookCorrectly() throws {
    let catalog = try CatalogLoader.loadBundled()
    let agu = catalog.require(SpeciesID(rawValue: "agumon_like"))
    let growth = try #require(agu.growth)
    #expect(growth.minAge == 172800)
    #expect(growth.candidates.count == 2)
    if case .careMistakes(let buckets, let multipliers) = growth.candidates[0].modifiers[0] {
        #expect(buckets == [0, 1, 3, 9])
        #expect(multipliers == [1.3, 1.0, 0.8, 0.3])
    } else {
        Issue.record("First modifier should be careMistakes")
    }
}

@Test func unknownEvolutionKindThrows() {
    let bad = """
    defaults:
      hungerDecayInterval: 720
      happinessDecayInterval: 1200
      poopMinDelay: 1200
      poopMaxDelay: 5400
      sleepWindow: { startHour: 21, endHour: 7 }
    species:
      foo:
        stage: rookie
        baseStats: { hp: 1, attack: 1, defense: 1, speed: 1, weight: 1 }
        evolution:
          minAge: 1
          candidates:
            - to: bar
              weight: 1.0
              modifiers:
                - kind: zorblax
                  multipliers: [1.0]
    """
    #expect(throws: CatalogLoadError.self) {
        _ = try CatalogLoader.load(yaml: bad)
    }
}
```

### 10. Directory tree

```
Sources/SimCore/
├── Config/
│   ├── Loader.swift
│   ├── RawCatalog.swift
│   └── SpeciesCatalog.swift
├── PRNG/...
├── Resources/
│   └── species.yaml
├── Rules/...
├── SimCore.swift
├── Tick/...
└── Types/...
```

## Checkpoint

```sh
swift test
```

Expected: forty-one tests pass (thirty-seven prior + four catalog loader). Run `swift test --filter CatalogLoaderTests` to confirm the YAML pipeline in isolation.

## Exercises

1. Add an `incrementalist_like` species with `hungerDecayInterval: 7200` (every 2 hours — the slow species) and a `panic_like` species with `hungerDecayInterval: 60` (every minute). Confirm via test that picking one or the other changes decay behavior in `tick` without changing any code.
2. Write a `CatalogLoader.validate(_:)` function that checks every evolution candidate's `to` exists in `species`. Make it throw at boot if a candidate points to an unknown species. Add a failing-then-passing test.
3. Move the YAML to JSON. The boot-time `Loader.load(yaml:)` becomes `load(json:)`. Everything else stays the same. This is the "the file format is not the architecture" rehearsal.

## What's next

Part 8 is the only rule that needs all of it — config (the candidate table), PRNG (weighted sampling), and history (modifier inputs). `chooseEvolution` consumes the catalog you just built, samples a destination from the modified weights, and emits the new species. After part 8, `SimCore` is content-complete.
