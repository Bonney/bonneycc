---
title: "Part 8 — Evolution: weighted sampling with modifiers"
date: 2026-05-17
series: deterministic-sim-core
part: 8
---

**Goal.** By the end of this part, you will have a `chooseEvolution` function that consumes the catalog from part 7, filters by hard constraints, applies care-mistakes and trainings modifiers, samples a destination from the resulting weighted distribution using the PRNG inside `PetState`, and is exercised by a golden distribution test.

## Prerequisites

- Parts 1–7 complete.
- `swift test` at forty-one.

## Concepts

1. **Weighted sampling is one function, not a class hierarchy.** Given `[(value, weight)]` and an RNG, pick one. Total weight, draw a uniform, walk the list. Twelve lines.
2. **Hard constraints filter, modifiers multiply.** A candidate is *eligible* (minAge satisfied, prerequisites met, etc.) or it isn't. Among eligible candidates, modifiers reshape the relative weights — they never gate.
3. **The chooser is content-agnostic.** Adding a new modifier kind is a new `case` in the `EvolutionModifier` enum and one line in `multiplier(for:_:)`. The chooser itself doesn't change.

## Step-by-step build

### 1. The modifier evaluation

Create `Sources/SimCore/Rules/Evolution+Modifiers.swift`:

```swift
import Foundation

extension EvolutionModifier {
    public func multiplier(history: History, needs: Needs) -> Double {
        switch self {
        case .careMistakes(let buckets, let multipliers):
            return bucketed(history.careMistakes, buckets: buckets, multipliers: multipliers)
        case .trainings(let thresholds, let multipliers):
            return thresholded(history.trainings, thresholds: thresholds, multipliers: multipliers)
        }
    }

    static func bucketed(_ value: Int, buckets: [Int], multipliers: [Double]) -> Double {
        precondition(buckets.count == multipliers.count,
                     "buckets and multipliers must align")
        var idx = multipliers.count - 1
        for (i, b) in buckets.enumerated() where value <= b {
            idx = i
            break
        }
        return multipliers[idx]
    }

    static func thresholded(_ value: Int, thresholds: [Int], multipliers: [Double]) -> Double {
        precondition(multipliers.count == thresholds.count + 1,
                     "multipliers must be one longer than thresholds")
        for (i, t) in thresholds.enumerated() where value < t {
            return multipliers[i]
        }
        return multipliers.last!
    }
}
```

The two shapes — bucketed and thresholded — cover the modifier patterns the YAML uses. New modifier kinds add new `case`s.

### 2. The weighted-sampling primitive

Create `Sources/SimCore/Rules/WeightedSampling.swift`:

```swift
import Foundation

public func sampleWeighted<T>(
    _ items: [(T, Double)],
    using rng: inout SplitMix64
) -> T? {
    let positives = items.filter { $0.1 > 0 }
    guard !positives.isEmpty else { return nil }
    let total = positives.reduce(0.0) { $0 + $1.1 }
    let draw = Double.random(in: 0..<total, using: &rng)
    var acc = 0.0
    for (value, weight) in positives {
        acc += weight
        if draw < acc { return value }
    }
    return positives.last?.0
}
```

This is a function — not a method on a type — because there's nothing to encapsulate. Returns `nil` if every weight is zero or the list is empty; callers decide what that means.

### 3. The chooser

Create `Sources/SimCore/Rules/Evolution.swift`:

```swift
import Foundation

extension SimulationRules {
    public static func chooseEvolution(
        from species: Species,
        history: History,
        needs: Needs,
        now: Date,
        rng: inout SplitMix64
    ) -> SpeciesID? {
        guard let growth = species.growth else { return nil }
        guard now.timeIntervalSince(history.bornAt) >= growth.minAge else { return nil }

        let viable = growth.candidates.filter {
            satisfiesHardConstraints($0, history: history, needs: needs)
        }
        guard !viable.isEmpty else { return species.id }

        let weighted: [(SpeciesID, Double)] = viable.map { cand in
            let mult = cand.modifiers.reduce(1.0) {
                $0 * $1.multiplier(history: history, needs: needs)
            }
            return (cand.to, max(0, cand.weight * mult))
        }
        return sampleWeighted(weighted, using: &rng) ?? species.id
    }

    static func satisfiesHardConstraints(
        _ candidate: EvolutionCandidate,
        history: History,
        needs: Needs
    ) -> Bool {
        // Hook for future content rules. Today: all candidates eligible.
        return true
    }
}
```

This is the entire growth engine. The function reads like the essay's pseudocode because the supporting types do the work.

### 4. Wire evolution into `tick`

Update `Sources/SimCore/Tick/Tick.swift` (entire file):

```swift
import Foundation

public enum SimulationRules {
    public static func tick(
        _ state: PetState,
        now: Date,
        catalog: SpeciesCatalog? = nil,
        calendar: Calendar = .current
    ) -> PetState {
        var s = state
        let raw = now.timeIntervalSince(s.lastTick)

        if raw < -TickConstants.backwardsAnomalyThreshold {
            s.flags.timeAnomaly = true
            s.flags.evolutionSuppressedUntil = s.lastTick
                .addingTimeInterval(TickConstants.anomalySuppressionDuration)
        }

        let elapsed = min(max(raw, 0), TickConstants.maxCatchUp)
        let advancedNow = s.lastTick.addingTimeInterval(elapsed)

        s = decayHunger(s, now: advancedNow)
        s = decayHappiness(s, now: advancedNow)
        s = advancePoopSchedule(s, now: advancedNow, rng: &s.rng)
        s = checkSleepWindow(s, now: advancedNow, calendar: calendar)
        s = checkEvolutionWindow(s, now: advancedNow, catalog: catalog, rng: &s.rng)

        s.lastTick = advancedNow
        return s
    }

    static func checkEvolutionWindow(
        _ state: PetState,
        now: Date,
        catalog: SpeciesCatalog?,
        rng: inout SplitMix64
    ) -> PetState {
        var s = state
        if let until = s.flags.evolutionSuppressedUntil, now < until {
            return s
        }
        guard case .idle = s.mode else { return s }
        guard let pick = chooseEvolution(
            from: s.species,
            history: s.history,
            needs: s.needs,
            now: now,
            rng: &rng
        ), pick != s.species.id else { return s }

        if let catalog {
            let next = catalog.require(pick)
            s.history.evolutions.append(
                EvolutionRecord(at: now, from: s.species.id, to: pick)
            )
            s.species = next
            s.stage = next.stage
        } else {
            s.mode = .evolving(to: pick)
        }
        return s
    }
}
```

`checkEvolutionWindow` is the bridge between the pure chooser and the live state. With a catalog supplied, evolution is applied in-place. Without one (tests, harness), the new species is recorded in `mode = .evolving(to:)` and a later call with a catalog resolves it.

### 5. Unit tests for the chooser

`Tests/SimCoreTests/EvolutionChooserTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

@Test func chooserReturnsNilWhenSpeciesHasNoGrowth() {
    var s = PetState.makeRookie()
    s.species.growth = nil
    var rng = SplitMix64(seed: 1)
    let pick = SimulationRules.chooseEvolution(
        from: s.species,
        history: s.history,
        needs: s.needs,
        now: s.history.bornAt.addingTimeInterval(99_999_999),
        rng: &rng
    )
    #expect(pick == nil)
}

@Test func chooserReturnsNilBeforeMinAge() throws {
    let catalog = try CatalogLoader.loadBundled()
    let s = PetState.makeRookie(catalog: catalog)
    var rng = SplitMix64(seed: 1)
    let pick = SimulationRules.chooseEvolution(
        from: s.species,
        history: s.history,
        needs: s.needs,
        now: s.history.bornAt.addingTimeInterval(60),
        rng: &rng
    )
    #expect(pick == nil)
}

@Test func chooserPicksFromCandidatesAfterMinAge() throws {
    let catalog = try CatalogLoader.loadBundled()
    let s = PetState.makeRookie(catalog: catalog)
    var rng = SplitMix64(seed: 1)
    let pick = SimulationRules.chooseEvolution(
        from: s.species,
        history: s.history,
        needs: s.needs,
        now: s.history.bornAt.addingTimeInterval(48 * 3600 + 1),
        rng: &rng
    )
    let allowed = Set(["greymon_like", "tyrano_like"].map { SpeciesID(rawValue: $0) })
    #expect(pick != nil)
    #expect(allowed.contains(pick!))
}

@Test func chooserIsDeterministicForSameSeed() throws {
    let catalog = try CatalogLoader.loadBundled()
    var rngA = SplitMix64(seed: 99)
    var rngB = SplitMix64(seed: 99)
    let s = PetState.makeRookie(catalog: catalog)
    let later = s.history.bornAt.addingTimeInterval(48 * 3600 + 1)
    let a = SimulationRules.chooseEvolution(
        from: s.species, history: s.history, needs: s.needs, now: later, rng: &rngA
    )
    let b = SimulationRules.chooseEvolution(
        from: s.species, history: s.history, needs: s.needs, now: later, rng: &rngB
    )
    #expect(a == b)
}
```

### 6. The golden distribution test

This is the headline test of the part. Run the chooser 10,000 times against a fixed seed, build a histogram, compare against an in-test expected histogram.

`Tests/SimCoreTests/EvolutionGoldenDistributionTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

@Test func evolutionDistributionMatchesGolden() throws {
    let catalog = try CatalogLoader.loadBundled()
    let s = PetState.makeRookie(catalog: catalog)
    let later = s.history.bornAt.addingTimeInterval(48 * 3600 + 1)

    var rng = SplitMix64(seed: 0xC0FFEE)
    var counts: [SpeciesID: Int] = [:]
    let runs = 10_000

    for _ in 0..<runs {
        let pick = SimulationRules.chooseEvolution(
            from: s.species, history: s.history, needs: s.needs,
            now: later, rng: &rng
        )!
        counts[pick, default: 0] += 1
    }

    let grey = counts[SpeciesID(rawValue: "greymon_like"), default: 0]
    let tyr  = counts[SpeciesID(rawValue: "tyrano_like"), default: 0]
    let greyRatio = Double(grey) / Double(runs)
    let tyrRatio  = Double(tyr)  / Double(runs)

    // careMistakes = 0 → multiplier 1.3 on greymon (weight 0.6 → 0.78)
    // trainings    = 0 → multiplier 0.8 on tyrano  (weight 0.4 → 0.32)
    // Normalized: greymon ≈ 0.709, tyrano ≈ 0.291.
    #expect(abs(greyRatio - 0.709) < 0.02)
    #expect(abs(tyrRatio  - 0.291) < 0.02)
}
```

The tolerance band (`0.02`) is wide enough to absorb run-to-run variance from a fixed seed (zero) plus the small-sample-size error inherent in 10,000 draws — which is why the expected ratios are derived analytically from the YAML, not eyeballed.

### 7. Directory tree

```
Sources/SimCore/Rules/
├── Evolution.swift
├── Evolution+Modifiers.swift
├── Happiness.swift
├── Hunger.swift
├── Poop.swift
├── Sleep.swift
└── WeightedSampling.swift
```

## Checkpoint

```sh
swift test
```

Expected: forty-six tests pass (forty-one prior + four chooser unit + one golden distribution).

## Exercises

1. Add a third candidate `nuzzle_like` to `agumon_like` with weight 0.1 and a `careMistakes` modifier that *boosts* it when mistakes are high. Update the golden test's expected ratios and confirm the test catches a wrong balance change (try setting the new candidate's weight to 1.0 and watch the test fail).
2. Add a hard constraint: `satisfiesHardConstraints` returns `false` if `needs.happiness < 2`. Write a test where `happiness = 1` results in the chooser returning `species.id` (stay) regardless of seed.
3. Replace `Double.random(in:0..<total, using:&rng)` in `sampleWeighted` with a manual `next() / UInt64.max` rescale. Confirm the determinism tests still pass and the golden histogram still lands inside the tolerance band. This is the rehearsal for "the PRNG implementation is the only source of truth."

## What's next

Part 9 takes `PetState` and gives it a home: a `SimStore` that owns the save format, the `schemaVersion`, autosave-on-mutation plus a 60-second backstop, rotating snapshots, and a worked migration example. After part 9, you can quit the CLI harness, restart it, and find the pet exactly where you left it.
