---
title: "Part 4 — Time as data: the tick function"
date: 2026-05-17
series: deterministic-sim-core
part: 4
---

**Goal.** By the end of this part, you will have a `SimulationRules.tick(_:now:)` function with no rules in it yet — but with `lastTick`, the 24-hour catch-up clamp, and clock-tampering detection all wired up and tested.

## Prerequisites

- Parts 1–3 complete.
- The instinct that reading `Date()` inside a function is now the wrong reflex.

## Concepts

1. **Time is an argument, not a side effect.** Every rule's signature accepts `now: Date`. The view layer is the only place that decides what `now` means.
2. **`lastTick` is load-bearing state.** It is on the save, not in memory. Lose it and resume is wrong.
3. **The catch-up window is bounded.** A user returning after a month should not fast-forward through eight evolutions in one frame. Clamp at 24 hours.
4. **Clock tampering is a real signal, not a paranoid one.** Phones move backwards routinely (DST, time-zone travel, kid in Settings). Detect the obvious case and stop rewarding the player.

## Step-by-step build

### 1. The constants

Create `Sources/SimCore/Tick/TickConstants.swift`:

```swift
import Foundation

public enum TickConstants {
    /// Maximum elapsed time the simulation will batch-process in a single tick.
    /// 24 real-time hours. Larger gaps are absorbed silently.
    public static let maxCatchUp: TimeInterval = 24 * 3600

    /// If `now` is earlier than `lastTick` by more than this, treat as anomaly.
    public static let backwardsAnomalyThreshold: TimeInterval = 30 * 60

    /// How long evolution is suppressed after a detected anomaly.
    public static let anomalySuppressionDuration: TimeInterval = 3600
}
```

Constants live in one file so a rebalance is one diff. The values come straight from the essay.

### 2. The tick function

Create `Sources/SimCore/Tick/Tick.swift`:

```swift
import Foundation

public enum SimulationRules {
    public static func tick(_ state: PetState, now: Date) -> PetState {
        var s = state
        let raw = now.timeIntervalSince(s.lastTick)

        if raw < -TickConstants.backwardsAnomalyThreshold {
            s.flags.timeAnomaly = true
            s.flags.evolutionSuppressedUntil = s.lastTick
                .addingTimeInterval(TickConstants.anomalySuppressionDuration)
        }

        let elapsed = min(max(raw, 0), TickConstants.maxCatchUp)
        let advancedNow = s.lastTick.addingTimeInterval(elapsed)

        // Rules go here in parts 5–8. Intentionally empty for now.

        s.lastTick = advancedNow
        return s
    }
}
```

The shape is the contract. Every rule added in later parts goes between the `// Rules go here` comment and the final `lastTick` assignment, and each one consumes `advancedNow` (not `now`) as its time argument. Using the clamped time everywhere is what guarantees rules can't see a `now` outside the catch-up window.

### 3. Tests for the tick contract

`Tests/SimCoreTests/TickContractTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

@Test func tickWithSameNowDoesNothing() {
    let s = PetState.makeRookie(now: Date(timeIntervalSince1970: 1000))
    let after = SimulationRules.tick(s, now: s.lastTick)
    #expect(after == s)
}

@Test func tickAdvancesLastTick() {
    let base = Date(timeIntervalSince1970: 1000)
    let s = PetState.makeRookie(now: base)
    let after = SimulationRules.tick(s, now: base.addingTimeInterval(60))
    #expect(after.lastTick == base.addingTimeInterval(60))
}

@Test func tickClampsCatchUpToTwentyFourHours() {
    let base = Date(timeIntervalSince1970: 0)
    let s = PetState.makeRookie(now: base)
    let veryLater = base.addingTimeInterval(30 * 24 * 3600) // 30 days
    let after = SimulationRules.tick(s, now: veryLater)
    #expect(after.lastTick == base.addingTimeInterval(24 * 3600))
}

@Test func tickDetectsBackwardsClock() {
    let base = Date(timeIntervalSince1970: 10_000)
    let s = PetState.makeRookie(now: base)
    let backwards = base.addingTimeInterval(-45 * 60) // 45 minutes back
    let after = SimulationRules.tick(s, now: backwards)
    #expect(after.flags.timeAnomaly == true)
    #expect(after.flags.evolutionSuppressedUntil ==
        base.addingTimeInterval(TickConstants.anomalySuppressionDuration))
}

@Test func smallBackwardsDriftIsNotAnomaly() {
    let base = Date(timeIntervalSince1970: 10_000)
    let s = PetState.makeRookie(now: base)
    let slightlyBackwards = base.addingTimeInterval(-5 * 60)
    let after = SimulationRules.tick(s, now: slightlyBackwards)
    #expect(after.flags.timeAnomaly == false)
}

@Test func backwardsTickDoesNotAdvanceLastTick() {
    let base = Date(timeIntervalSince1970: 10_000)
    let s = PetState.makeRookie(now: base)
    let after = SimulationRules.tick(s, now: base.addingTimeInterval(-60))
    #expect(after.lastTick == base)
}
```

Six tests against an empty rules section. Read them as a contract spec: when the rules land in part 5, they will do their work *within* this envelope. The envelope is what we're locking down now.

### 4. The "every test is a one-liner" payoff

Look at `tickAdvancesLastTick`. There's no `setUp`, no async, no main actor, no mock store. Three lines: make a state, call `tick`, assert. The total cost of the value-typed-state decision in part 2 is paying for itself now. Every subsequent rule test in parts 5–8 has this shape.

### 5. Why `tick` is on a namespace enum

The function lives on `SimulationRules`, not on `PetState`. Two reasons.

First, `tick(_:now:)` is a transformation, not a behavior. `PetState` is data. Mixing the two makes it harder to add a second variant (`tickWithTrace`, `tickForBattle`) without a swarm of overloads on the data type.

Second, future rules will need parameters that don't live on `PetState` — config, opponents, network inputs. Hanging them all off `PetState.tick(...)` would force `PetState` to know about everything. Hanging them off `SimulationRules.tick(...)` does not.

This is the same shape as `Math.sin(x)`: the data doesn't own the operation.

### 6. Directory tree

```
Sources/SimCore/
├── SimCore.swift
├── PRNG/
│   ├── README.md
│   └── SplitMix64.swift
├── Tick/
│   ├── Tick.swift
│   └── TickConstants.swift
└── Types/
    └── ... (unchanged from part 3)
```

## Checkpoint

```sh
swift test --filter TickContractTests
```

Expected: six tests pass. Combined with everything from parts 1–3:

```sh
swift test
```

Should now report nineteen tests passing across four targets.

## Exercises

1. Add a `tickedCount: Int` field to `Flags` and bump it inside `tick`. Write a test that confirms it advances. Then realize this is exactly the wrong thing — `tick` should be idempotent on no-op calls (`tickWithSameNowDoesNothing`). Revert. The exercise is to feel the trap.
2. Add a test that asserts: if `raw` is exactly `-30 * 60` (the threshold), it is *not* flagged as anomaly. (Hint: the code uses `<`, not `<=`.) This is the test you write because the off-by-one matters at the boundary.
3. Implement a `dryTick(_:now:)` that returns the would-be result *without* mutating `lastTick`. Useful for previews and tests. Confirm it does not introduce any path where rules see different inputs than the real `tick`.

## What's next

Part 5 writes the first real rule — hunger decay — inside the tick envelope we just built. Once the pattern is set (pure function, takes the clamped `now`, no `Date()` call inside, mutates a copy and returns it, tested with a one-line factory), parts 6 and 8 just keep applying it. The "is this rule correct" question becomes structural: if the rule has the right signature and the right test shape, it has the right behavior under catch-up too.
