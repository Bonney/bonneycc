---
title: "Part 6 — The rest of the needs: happiness, poop, sleep"
date: 2026-05-17
series: deterministic-sim-core
part: 6
---

**Goal.** By the end of this part, you will have three more rules — `decayHappiness`, `advancePoopSchedule`, `checkSleepWindow` — each tested against the six-shape pattern from part 5, and all wired into `tick`.

## Prerequisites

- Parts 1–5 complete.
- `swift test` at twenty-six.

## Concepts

1. **Cadence is per-rule.** Hunger ticks every 12 minutes. Happiness every 20. Poop schedules at a uniform random interval after each feeding. Sleep is a window of local time. The tick function calls all of them; each picks its own time math.
2. **The PRNG appears the first time here.** Poop scheduling needs a random delay. The call signature changes accordingly: `(state, now: rng:)`. The PRNG lives inside `state.rng`, so we mutate it via `&s.rng`.
3. **Local time of day requires a `Calendar`, not arithmetic.** Sleep windows cross midnight, time zones shift, DST exists. Use `Calendar.current` *inside* the rule — that's not a clock read, it's a derivation from the `now` parameter.

## Step-by-step build

### 1. Happiness — same shape as hunger

Create `Sources/SimCore/Rules/Happiness.swift`:

```swift
import Foundation

extension SimulationRules {
    public static func decayHappiness(_ state: PetState, now: Date) -> PetState {
        var s = state
        let interval = s.species.happinessDecayInterval
        guard interval > 0 else { return s }
        let elapsed = now.timeIntervalSince(s.lastHappinessDecay)
        let ticks = Int(elapsed / interval)
        guard ticks > 0 else { return s }
        s.needs.happiness = max(0, s.needs.happiness - ticks)
        s.lastHappinessDecay = s.lastHappinessDecay
            .addingTimeInterval(Double(ticks) * interval)
        return s
    }
}
```

Identical shape to `decayHunger`. The temptation to extract a `decay(_:keyPath:interval:last:)` helper is real and wrong: it's two functions, not five copies, and Swift's keypath generics make the abstraction noisier than the duplication. Wait until there are five of these before extracting.

### 2. Poop — first rule with RNG

Create `Sources/SimCore/Rules/Poop.swift`:

```swift
import Foundation

extension SimulationRules {
    public static let poopMinDelay: TimeInterval = 20 * 60
    public static let poopMaxDelay: TimeInterval = 90 * 60

    public static func advancePoopSchedule(
        _ state: PetState,
        now: Date,
        rng: inout SplitMix64
    ) -> PetState {
        var s = state

        if s.nextPoopAt == nil {
            s.nextPoopAt = schedulePoop(after: now, rng: &rng)
        }

        while let due = s.nextPoopAt, due <= now {
            s.needs.cleanliness = max(0, s.needs.cleanliness - 1)
            s.nextPoopAt = schedulePoop(after: due, rng: &rng)
            if s.needs.cleanliness == 0 {
                s.history.careMistakes += 1
            }
        }
        return s
    }

    static func schedulePoop(after t: Date, rng: inout SplitMix64) -> Date {
        let span = poopMaxDelay - poopMinDelay
        let offset = Double.random(in: 0..<span, using: &rng) + poopMinDelay
        return t.addingTimeInterval(offset)
    }
}
```

Three things to notice.

First, the `while` loop. A long catch-up may include multiple poops; each pops the schedule and re-schedules. The loop is bounded by `now` so it terminates.

Second, every random call goes through `using: &rng`. The grep-lint test from part 3 catches it if you forget.

Third, `careMistakes` increments only when cleanliness hits zero. This is a balance choice — you can adjust it, but the point is that history is being updated *inside the rule*, deterministically, as part of the same function call. Evolution in part 8 reads `history.careMistakes` and shapes outcomes accordingly. No event bus, no observer.

### 3. Sleep — local-time gating

Create `Sources/SimCore/Rules/Sleep.swift`:

```swift
import Foundation

extension SimulationRules {
    public static func checkSleepWindow(
        _ state: PetState,
        now: Date,
        calendar: Calendar = .current
    ) -> PetState {
        var s = state
        let hour = calendar.component(.hour, from: now)
        let inWindow = isInWindow(hour: hour, window: s.species.sleepWindow)

        switch s.mode {
        case .idle, .alerting:
            if inWindow { s.mode = .sleeping(since: now) }
        case .sleeping:
            if !inWindow { s.mode = .idle }
        default:
            break
        }
        return s
    }

    static func isInWindow(hour: Int, window: SleepWindow) -> Bool {
        let start = window.startHour
        let end = window.endHour
        if start <= end {
            return hour >= start && hour < end
        } else {
            // Crosses midnight (e.g. 21..7)
            return hour >= start || hour < end
        }
    }
}
```

The `calendar` parameter is what makes this testable. Production passes `Calendar.current`; tests pass a fixed-time-zone calendar. The function never calls `Calendar.current` itself, never calls `Date()`, never reads `TimeZone.current` directly — all of those happen at the *call site*, which is `tick`. The rule is still pure.

`isInWindow` is the off-by-one trap. The default rookie window is `21..7` (9 PM to 7 AM, crossing midnight). The two branches handle wrap and no-wrap explicitly, and the unit tests in step 5 hit every boundary.

### 4. Wire the new rules into `tick`

Update `Sources/SimCore/Tick/Tick.swift` (entire file):

```swift
import Foundation

public enum SimulationRules {
    public static func tick(
        _ state: PetState,
        now: Date,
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

        s.lastTick = advancedNow
        return s
    }
}
```

The `calendar` parameter on `tick` defaults to `.current` so the production call site stays one argument. Tests pass a UTC calendar to remove time-zone variance. The body grew by three lines, exactly as promised in part 4.

### 5. Tests

`Tests/SimCoreTests/HappinessDecayTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

@Test func happinessDecaysOneTickPerInterval() {
    var s = PetState.makeRookie(now: Date(timeIntervalSince1970: 0))
    s.needs.happiness = 4
    let after = SimulationRules.decayHappiness(
        s, now: Date(timeIntervalSince1970: 20 * 60)
    )
    #expect(after.needs.happiness == 3)
}

@Test func happinessNeverGoesNegative() {
    var s = PetState.makeRookie(now: Date(timeIntervalSince1970: 0))
    s.needs.happiness = 0
    let after = SimulationRules.decayHappiness(
        s, now: Date(timeIntervalSince1970: 24 * 3600)
    )
    #expect(after.needs.happiness == 0)
}
```

`Tests/SimCoreTests/PoopScheduleTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

@Test func poopIsScheduledOnFirstTick() {
    var s = PetState.makeRookie(seed: 1)
    s.nextPoopAt = nil
    let after = SimulationRules.advancePoopSchedule(
        s, now: s.lastTick, rng: &s.rng
    )
    #expect(after.nextPoopAt != nil)
    let delay = after.nextPoopAt!.timeIntervalSince(s.lastTick)
    #expect(delay >= SimulationRules.poopMinDelay)
    #expect(delay < SimulationRules.poopMaxDelay)
}

@Test func poopIsAppliedWhenDue() {
    var s = PetState.makeRookie(seed: 1)
    s.needs.cleanliness = 4
    s.nextPoopAt = s.lastTick.addingTimeInterval(60)
    let after = SimulationRules.advancePoopSchedule(
        s,
        now: s.lastTick.addingTimeInterval(120),
        rng: &s.rng
    )
    #expect(after.needs.cleanliness == 3)
    #expect(after.nextPoopAt!.timeIntervalSince(s.lastTick) > 120)
}

@Test func multipleOverduePoopsBatch() {
    var s = PetState.makeRookie(seed: 1)
    s.needs.cleanliness = 4
    s.nextPoopAt = s.lastTick.addingTimeInterval(60)
    let after = SimulationRules.advancePoopSchedule(
        s,
        now: s.lastTick.addingTimeInterval(24 * 3600),
        rng: &s.rng
    )
    #expect(after.needs.cleanliness == 0)
    #expect(after.history.careMistakes >= 1)
}

@Test func poopSchedulingIsDeterministicForFixedSeed() {
    var a = PetState.makeRookie(seed: 42); a.nextPoopAt = nil
    var b = PetState.makeRookie(seed: 42); b.nextPoopAt = nil
    let aAfter = SimulationRules.advancePoopSchedule(a, now: a.lastTick, rng: &a.rng)
    let bAfter = SimulationRules.advancePoopSchedule(b, now: b.lastTick, rng: &b.rng)
    #expect(aAfter.nextPoopAt == bAfter.nextPoopAt)
}
```

The fourth test is the determinism canary. If `advancePoopSchedule` ever stops being deterministic, this is the first thing that fails.

`Tests/SimCoreTests/SleepWindowTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

private func utcCalendar() -> Calendar {
    var c = Calendar(identifier: .gregorian)
    c.timeZone = TimeZone(identifier: "UTC")!
    return c
}

private func date(year: Int, month: Int, day: Int, hour: Int) -> Date {
    var c = DateComponents()
    c.year = year; c.month = month; c.day = day; c.hour = hour
    c.timeZone = TimeZone(identifier: "UTC")!
    return Calendar(identifier: .gregorian).date(from: c)!
}

@Test func sleepStartsInsideWindow() {
    var s = PetState.makeRookie()
    s.mode = .idle
    let midnight = date(year: 2026, month: 5, day: 1, hour: 0) // 21..7 window covers this
    let after = SimulationRules.checkSleepWindow(s, now: midnight, calendar: utcCalendar())
    if case .sleeping = after.mode {} else {
        Issue.record("Expected sleeping, got \(after.mode)")
    }
}

@Test func sleepEndsOutsideWindow() {
    var s = PetState.makeRookie()
    s.mode = .sleeping(since: Date(timeIntervalSince1970: 0))
    let noon = date(year: 2026, month: 5, day: 1, hour: 12)
    let after = SimulationRules.checkSleepWindow(s, now: noon, calendar: utcCalendar())
    #expect(after.mode == .idle)
}

@Test func sleepWindowBoundaryIsHalfOpen() {
    // Window starts at 21 inclusive, ends at 7 exclusive.
    let win = SleepWindow(startHour: 21, endHour: 7)
    #expect(SimulationRules.isInWindow(hour: 21, window: win) == true)
    #expect(SimulationRules.isInWindow(hour: 6,  window: win) == true)
    #expect(SimulationRules.isInWindow(hour: 7,  window: win) == false)
    #expect(SimulationRules.isInWindow(hour: 20, window: win) == false)
}

@Test func nonWrappingWindowAlsoWorks() {
    let win = SleepWindow(startHour: 13, endHour: 15) // afternoon nap
    #expect(SimulationRules.isInWindow(hour: 13, window: win) == true)
    #expect(SimulationRules.isInWindow(hour: 14, window: win) == true)
    #expect(SimulationRules.isInWindow(hour: 15, window: win) == false)
    #expect(SimulationRules.isInWindow(hour: 12, window: win) == false)
}
```

### 6. Directory tree

```
Sources/SimCore/Rules/
├── Happiness.swift
├── Hunger.swift
├── Poop.swift
└── Sleep.swift
```

## Checkpoint

```sh
swift test
```

Expected: thirty-seven tests passing (twenty-six prior + two happiness + four poop + four sleep + one integration if you add it).

## Exercises

1. Add `decayEnergy` that drops by 1 every 30 minutes while *not* in `sleeping` mode and recovers by 1 every 15 minutes *in* `sleeping` mode. Write the six-shape suite. Sleeping for a full window should fully restore energy.
2. Make `poopMinDelay` and `poopMaxDelay` species fields rather than module constants. Update tests accordingly. This is the precursor to part 7 — every constant in this file should ultimately live in YAML.
3. Add a scenario test: starting from full needs, run `tick` once per simulated minute for 18 hours, never feeding or cleaning. Assert the pet is dead (or close to it). This is the scaffold for the scenario-test layer in part 10.

## What's next

Part 7 takes the constants currently scattered across rule files (`12 * 60`, `20 * 60`, `21..7`) and moves them to YAML, parsed at boot. The same rule functions stay; they read their numbers from `state.species` instead of from literals. After part 7 the code is generic and the *game* lives in a text file.
