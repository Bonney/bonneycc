---
title: "Part 5 — The first rule: hunger decay"
date: 2026-05-17
series: deterministic-sim-core
part: 5
---

**Goal.** By the end of this part, you will have the first decay rule (`decayHunger`) wired into `tick`, with a test pattern you'll reuse for every later rule.

## Prerequisites

- Parts 1–4 complete.
- `swift test` passes (nineteen tests).

## Concepts

1. **A rule is a pure function `(PetState, now: Date) -> PetState`.** It reads state, returns new state. It doesn't read the clock. It doesn't perform I/O. It doesn't allocate a class. If it needs randomness, it takes `inout SplitMix64`.
2. **Cadence math, not iteration.** A 24-hour catch-up does not loop 86,400 times. It computes "how many of my intervals fit in this window" once, multiplies, applies.
3. **The `last…At` field is per subsystem.** Each rule advances its own watermark, not the shared `lastTick`. That's how rules with different cadences (12 minutes, 20 minutes, random) compose under the same `tick`.

## Step-by-step build

### 1. The rule

Create `Sources/SimCore/Rules/Hunger.swift`:

```swift
import Foundation

extension SimulationRules {
    public static func decayHunger(_ state: PetState, now: Date) -> PetState {
        var s = state
        let interval = s.species.hungerDecayInterval
        guard interval > 0 else { return s }
        let elapsed = now.timeIntervalSince(s.lastHungerDecay)
        let ticks = Int(elapsed / interval)
        guard ticks > 0 else { return s }
        s.needs.hunger = max(0, s.needs.hunger - ticks)
        s.lastHungerDecay = s.lastHungerDecay
            .addingTimeInterval(Double(ticks) * interval)
        return s
    }
}
```

Five points worth being explicit about:

- No `Date()` call. `now` is the input.
- No random call. Hunger decay is deterministic.
- The `interval > 0` guard prevents a config bug (zero interval) from crashing or looping forever.
- `Int(elapsed / interval)` is the batching step — one division regardless of catch-up size.
- `lastHungerDecay` advances by exactly `ticks * interval`, not by `elapsed`. The remainder stays as accumulated time, so the *next* tick can credit it. Skipping this is how decays get off by half an interval after every catch-up.

### 2. Wire it into `tick`

Update `Sources/SimCore/Tick/Tick.swift` (entire file):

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

        s = decayHunger(s, now: advancedNow)

        s.lastTick = advancedNow
        return s
    }
}
```

The `tick` body grows by exactly one line per rule from here on out.

### 3. The test pattern

`Tests/SimCoreTests/HungerDecayTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

@Test func hungerDecaysOneTickPerInterval() {
    var s = PetState.makeRookie(now: Date(timeIntervalSince1970: 0))
    s.needs.hunger = 4
    let after = SimulationRules.decayHunger(
        s, now: Date(timeIntervalSince1970: 12 * 60)
    )
    #expect(after.needs.hunger == 3)
    #expect(after.lastHungerDecay == Date(timeIntervalSince1970: 12 * 60))
}

@Test func hungerDecaysMultipleTicksInOneCall() {
    var s = PetState.makeRookie(now: Date(timeIntervalSince1970: 0))
    s.needs.hunger = 4
    let after = SimulationRules.decayHunger(
        s, now: Date(timeIntervalSince1970: 60 * 60) // five intervals
    )
    #expect(after.needs.hunger == 0)
    #expect(after.lastHungerDecay == Date(timeIntervalSince1970: 60 * 60))
}

@Test func hungerNeverGoesNegative() {
    var s = PetState.makeRookie(now: Date(timeIntervalSince1970: 0))
    s.needs.hunger = 1
    let after = SimulationRules.decayHunger(
        s, now: Date(timeIntervalSince1970: 24 * 3600)
    )
    #expect(after.needs.hunger == 0)
}

@Test func hungerDecayCarriesRemainderForward() {
    var s = PetState.makeRookie(now: Date(timeIntervalSince1970: 0))
    s.needs.hunger = 4
    let interval: TimeInterval = 12 * 60
    let irregular = Date(timeIntervalSince1970: 1.5 * interval)
    let after = SimulationRules.decayHunger(s, now: irregular)
    #expect(after.needs.hunger == 3)
    #expect(after.lastHungerDecay == Date(timeIntervalSince1970: interval))
    // 30s remainder is not lost — it lives in (now - lastHungerDecay).
    let next = SimulationRules.decayHunger(
        after, now: Date(timeIntervalSince1970: 2 * interval)
    )
    #expect(next.needs.hunger == 2)
}

@Test func hungerDecayIsPure() {
    let s = PetState.makeRookie(now: Date(timeIntervalSince1970: 0))
    let snapshot = s
    _ = SimulationRules.decayHunger(s, now: Date(timeIntervalSince1970: 12 * 60))
    #expect(s == snapshot)
}

@Test func tickInvokesHungerDecay() {
    var s = PetState.makeRookie(now: Date(timeIntervalSince1970: 0))
    s.needs.hunger = 4
    let after = SimulationRules.tick(
        s, now: Date(timeIntervalSince1970: 12 * 60)
    )
    #expect(after.needs.hunger == 3)
}
```

These six tests are the *template* every later rule reuses, in this order:

1. **One interval → one decrement.**
2. **N intervals → N decrements in one call** (batch-correctness).
3. **Clamps at the floor** (never negative, never above max).
4. **Remainder carries forward** (don't lose the fractional interval).
5. **Purity** (input is unchanged, function returns new value).
6. **Integration** (`tick` invokes the rule when invoked itself).

Every rule in parts 6 and 8 ships with these six. Where the tests are different, it's because the rule is genuinely different in shape (uses RNG, is gated by a window, etc.) — and the difference shows up structurally.

### 4. A scenario test foreshadow

This is the test that proves the catch-up clamp + the decay batching together produce sensible behavior:

`Tests/SimCoreTests/CatchUpHungerTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

@Test func aMonthAwayDoesNotKillTheHungerCounter() {
    var s = PetState.makeRookie(now: Date(timeIntervalSince1970: 0))
    s.needs.hunger = 4

    let oneMonthLater = Date(timeIntervalSince1970: 30 * 24 * 3600)
    let after = SimulationRules.tick(s, now: oneMonthLater)

    // 24h cap. 24h / 12min = 120 ticks. Hunger drops to 0 (floor).
    #expect(after.needs.hunger == 0)
    // lastTick is clamped at 24h after `lastTick`, not 30 days.
    #expect(after.lastTick == Date(timeIntervalSince1970: 24 * 3600))
}
```

This is the test that catches the regression where someone "fixes" the clamp to apply only to certain rules. The clamp is at the tick layer; rules see clamped time. Don't change that.

### 5. Directory tree

```
Sources/SimCore/
├── SimCore.swift
├── PRNG/
│   ├── README.md
│   └── SplitMix64.swift
├── Rules/
│   └── Hunger.swift
├── Tick/
│   ├── Tick.swift
│   └── TickConstants.swift
└── Types/
    └── ... (unchanged)
```

## Checkpoint

```sh
swift test --filter SimCoreTests
```

Expected: twenty-six tests pass (nineteen prior + six hunger + one catch-up scenario).

## Exercises

1. Add a `feed(_:kind:now:)` intent function that bumps `hunger` by 1 (capped at 4) and increments `history.feedings`. Write the six-shape test suite for it.
2. Change `hungerDecayInterval` for the test species from 12 minutes to 30 seconds. Note which tests break and why — the constants are baked into the assertions, not the production code, so the breakage stays in tests. This is the cost-of-rebalance rehearsal.
3. Write a test where `now` is *before* `lastHungerDecay` (a paradox the catch-up clamp shouldn't allow but the function should handle gracefully anyway). Assert the function returns the state unchanged.

## What's next

Part 6 adds the remaining decay/scheduling rules — happiness (same shape, different cadence), poop (uses the PRNG to schedule the next event), and sleep (gated by local time-of-day, which gets interesting). Each one follows the part-5 template, and each one's tests fit on a single screen.
