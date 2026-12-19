---
title: Designing a Deterministic, UI-Agnostic Simulation Core in Swift
date: 2026-05-16
---

*(This is a **mock** article, generated using Claude Code based on the content of my Apple Notes.)*

There's a category of app where the simulation has to keep being correct when nobody is watching. Virtual pets. Idle games. Life sims. Habit trackers with streaks. Anything with a growth window, a cooldown, or a decay timer.

Most Swift sample code for this kind of app puts the "tick" inside a `TimelineView` or a `Timer.scheduledTimer`, reads `Date()` from inside rule functions, and stores game state as a tangle of `@Observable` classes. It demos beautifully for thirty seconds. Then the user backgrounds the app, takes a flight, changes time zones, force-quits it, and reopens it fourteen hours later — and the simulation is wrong in some way nobody can reproduce.

This is the architecture I landed on while designing an original-style virtual pet (Digimon-inspired, no licensed assets — needs decay, sleep windows, evolution, link battles, the whole shape). The pattern generalizes to anything that runs in wall-clock time and has to survive being put down.

The thesis is small and stubborn: **the simulation is a pure Swift library**. It is **deterministic** — same inputs, same outputs, every time. It is **UI-agnostic** — no SwiftUI, no Combine, no Foundation timers inside the rules. And it treats **time as data** — the current `Date` is an argument to `tick`, never read from inside it. Everything else — rendering, persistence, networking — bolts on around it.

## The layer cake

Four packages, each one not allowed to know about the one above it:

```
┌───────────────────────────────┐
│ SimUI    (SwiftUI, audio)     │
├───────────────────────────────┤
│ SimStore (autosave, iCloud)   │
├───────────────────────────────┤
│ SimLink  (Multipeer, BLE)     │
├───────────────────────────────┤
│ SimCore  (pure Swift rules)   │
└───────────────────────────────┘
```

`SimCore` has no `import SwiftUI`, no `Date()` inside rule functions, no I/O. It compiles for Linux. You can run it from a CLI harness before any UI exists, which is exactly what you should do.

`SimStore` knows how to load and save a `SaveGame` value. It does not know what the fields mean.

`SimLink` knows how to send bytes between two devices. It does not know what a battle is.

`SimUI` knows how to draw a 1-bit sprite and how to call `feed()` when the user taps the food button. It does not know how hunger decays.

The point of the split isn't aesthetic. It's that each layer can be tested without the one above it, and each layer can be replaced without the one below it changing. Apple ships a new SwiftUI lifecycle API every June. The rules of your simulation should not care.

## Determinism as a feature, not a fetish

Determinism in a single-player game sounds like over-engineering until you need it. Three places where it pays for itself:

1. **Reproducible bug reports.** A seed plus an input log replays any user's session exactly. "My pet died and I don't know why" becomes a unit test in five minutes.
2. **Golden tests for balance.** Evolution-odds distributions become checked-in expected histograms, not gut feelings.
3. **Fair link battles, no server.** Two devices exchange seeds, XOR them, and arrive at the same battle outcome independently. Anti-cheat becomes "do our state hashes match after each volley."

Enforcing it in Swift takes three rules:

**Pick a real PRNG.** `SystemRandomNumberGenerator` is fine for shuffling a deck on the home screen and useless for anything else. Use SplitMix64 or PCG32. Implement Swift's `RandomNumberGenerator` protocol so you can still call `Int.random(in: 0..<10, using: &rng)` and `Array.shuffled(using: &rng)`:

```swift
public struct SplitMix64: RandomNumberGenerator {
    public var state: UInt64
    public init(seed: UInt64) { state = seed }

    public mutating func next() -> UInt64 {
        state &+= 0x9E3779B97F4A7C15
        var z = state
        z = (z ^ (z >> 30)) &* 0xBF58476D1CE4E5B9
        z = (z ^ (z >> 27)) &* 0x94D049BB133111EB
        return z ^ (z >> 31)
    }
}
```

**The PRNG state lives inside the save.** It is not a singleton, it is not on the view model, it is not in `UserDefaults`. It is a field on `PetState`. When you save, you save the seed. When you load, you load the seed. This is what makes "replay this exact session" a one-line operation.

**Every rule takes `now` and `rng` as parameters.** Not properties. Not globals. Not `@Environment`. Parameters. The signature you defend is:

```swift
func tick(_ state: PetState, now: Date, rng: inout SplitMix64) -> PetState
```

Once that's the shape, a rule that calls `Date()` or `Bool.random()` without `using:` is a determinism bug, and reviewers can find it by eye. You can't lint for it, so you have to design it out.

Here's hunger decay, the simplest rule in the system:

```swift
func decayHunger(_ state: PetState, now: Date) -> PetState {
    var s = state
    let interval = s.species.hungerDecayInterval
    let elapsed = now.timeIntervalSince(s.lastHungerDecay)
    let ticks = Int(elapsed / interval)
    guard ticks > 0 else { return s }
    s.needs.hunger = max(0, s.needs.hunger - ticks)
    s.lastHungerDecay = s.lastHungerDecay.addingTimeInterval(Double(ticks) * interval)
    return s
}
```

Notice what's *not* in there: no `Date()`, no `Timer`, no random call (hunger decay is deterministic — no need for one). The function is pure. Given a state and a `now`, the output is fully determined. You can call it a million times in a test and get a million identical answers.

## Time as data

The 1 Hz `Timer` approach feels right and is wrong. It's wrong because it assumes the app is in the foreground, which it isn't, and it assumes the clock moves forward at one second per second, which on a phone it doesn't.

The real tick is RTC-driven. Every time you call `tick`, you compute `elapsed = now - state.lastTick` and advance the simulation by that many seconds. The view layer calls `tick` once per second when visible, on every foreground transition, on every push notification, and on app launch. The rules don't care which.

Three things make this work in practice.

**Clamp the catch-up.** A user returning after a month should not fast-forward through eight evolutions in one frame. Clamp `elapsed` to 24 hours. If they want more, they can come back tomorrow.

**Batch the catch-up.** Do not loop 86,400 times. Each subsystem knows its own cadence — hunger decays every 12 minutes, poop is scheduled at a uniform random interval after each feeding, sleep is gated by local time of day — and each one computes "how many of my intervals fit inside this elapsed window" in one math step. The same code path runs whether `elapsed` is one second or 24 hours.

**Detect clock tampering.** People *will* set their phone clock forward to skip the sleep timer. They will *also* set it backward without meaning to (time zones, daylight saving, a kid playing with Settings). If `now < state.lastTick - 30 minutes`, set a `timeAnomaly` flag on the save, suppress evolution for one real-time hour, and log it. Don't punish — just don't reward.

The catch-up function ends up looking like this:

```swift
public func tick(_ state: PetState, now: Date) -> PetState {
    var s = state
    let raw = now.timeIntervalSince(s.lastTick)

    if raw < -30 * 60 {
        s.flags.timeAnomaly = true
        s.flags.evolutionSuppressedUntil = s.lastTick.addingTimeInterval(3600)
    }

    let elapsed = min(max(raw, 0), 24 * 3600)
    let advancedNow = s.lastTick.addingTimeInterval(elapsed)

    s = decayHunger(s, now: advancedNow)
    s = decayHappiness(s, now: advancedNow)
    s = advancePoopSchedule(s, now: advancedNow)
    s = checkSleepWindow(s, now: advancedNow)
    s = checkEvolutionWindow(s, now: advancedNow, rng: &s.rng)

    s.lastTick = advancedNow
    return s
}
```

`lastTick` is the load-bearing piece. It is a field on the saved state, not a property of the view model. It's what makes resume correct. Lose it and you lose all of this.

## The state machine you can actually serialize

The temptation is to model the pet with classes. An `Observable` `Pet` with a `Needs` reference, a `Stats` reference, an array of `EvolutionHistory` events. This is wrong for the same reason putting `Date()` inside rules is wrong: it makes the simulation hard to copy, hard to compare, hard to save, hard to test.

`SimCore` state is a tree of `Codable, Equatable` value types. `JSONEncoder` is your save format. `==` is your "did anything change" check. `let snapshot = state` is your time-travel debugger.

```swift
public struct PetState: Codable, Equatable {
    public var id: CreatureID
    public var species: Species
    public var stage: Stage
    public var stats: Stats
    public var needs: Needs
    public var history: History
    public var flags: Flags
    public var rng: SplitMix64
    public var lastTick: Date
    public var lastHungerDecay: Date
    public var nextPoopAt: Date?
}
```

The thing that surprises people: every `last…At` and `next…At` date is part of the state, not metadata, not a cache, not a `UserDefaults` entry. They travel with the save. They are how the simulation knows where it was when it was last awake.

The high-level state machine is an explicit `enum`, not a pile of booleans:

```swift
public enum Mode: Codable, Equatable {
    case idle
    case alerting(reason: AlertReason)
    case waitingLights
    case sleeping(since: Date)
    case evolving(to: SpeciesID)
    case battling(BattleID)
    case dead
}
```

Exhaustive `switch` over `Mode` means that adding a new state — say, `case hatching(progress: Double)` — turns into a compiler error in every rule that has to consider it. That's the kind of "the compiler is helping me ship correctly" payoff that justifies the boilerplate of writing the enum in the first place.

## Configuration is content, not code

Evolution weights, decay intervals, poop schedules — these belong in YAML or JSON, loaded at boot. Two reasons.

First, you can rebalance without recompiling. Once anyone other than you is playing the game, this matters. "Hunger decays too fast on Rookie" should be a config change, not a TestFlight build.

Second, the rules become generic. Instead of `if species == .agumonLike { ... }` you have a table-driven `chooseEvolution` function that reads candidates and modifiers from the species definition.

```yaml
evolution:
  agumon_like:
    minAge: 172800   # 48 hours of game time
    candidates:
      - toSpecies: greymon_like
        weight: 0.6
        modifiers:
          - kind: careMistakes
            buckets: [0, 1, 3, 9]
            multipliers: [1.3, 1.0, 0.8, 0.3]
      - toSpecies: tyrano_like
        weight: 0.4
        modifiers:
          - kind: trainings
            thresholds: [10, 30]
            multipliers: [0.8, 1.2, 1.4]
```

The rule that consumes this is a dozen lines: filter candidates by hard constraints, multiply weights by modifier outputs, sample one with the seeded RNG, fall back to "stay in current species" if nothing satisfies.

```swift
func chooseEvolution(
    from species: Species,
    history: History,
    needs: Needs,
    rng: inout SplitMix64
) -> SpeciesID {
    let viable = species.growth.candidates.filter {
        satisfiesHardConstraints($0, history, needs)
    }
    let weighted = viable.map { cand -> (SpeciesID, Double) in
        let w = cand.modifiers.reduce(cand.weight) { acc, m in
            acc * m.multiplier(for: history, needs)
        }
        return (cand.toSpecies, max(0, w))
    }
    return sampleWeighted(weighted, using: &rng) ?? species.id
}
```

This function is the entire growth engine. Everything that makes one species different from another lives in the config. The code is generic.

## Persistence and migrations

Three rules for saving long-running simulation state.

**Autosave on every meaningful mutation** *and* every 60 seconds. The "every mutation" save catches the common case. The 60-second backstop catches the case where the app is killed by the OS between mutations.

**Version the schema from day one.** Even when v1 is the only version. Future-you, adding a `weight` field to `Needs` in three months, will thank present-you for putting a `schemaVersion: Int` at the top of `SaveGame` and writing a one-line migration. Skip this and you will eventually ship a build that wipes saves.

**Snapshots are cheap, keep them.** Keep the last N saves rotating in the app group container. Restoring from yesterday's snapshot is a feature ("undo my mistakes from this morning"), not just a recovery tool.

iCloud Key-Value Store is fine for "which species has the player seen" and similar small, append-only sets. The actual save goes in a CloudKit-backed document or in a file synced via iCloud Drive. Don't try to fit a 50 KB serialized state into KVS — you'll hit the size limit eventually and the failure mode is silent.

## Testing strategy

This is the section that justifies all the architectural pain. Because `SimCore` is pure and deterministic, every kind of test gets cheaper.

**Unit tests** are one-liners. Call a rule, assert on the returned state. There's no setup, no mock, no waiting:

```swift
@Test func hungerDecaysOneTickPerInterval() {
    var s = makeRookie(hunger: 4)
    s.lastHungerDecay = Date(timeIntervalSince1970: 0)
    let after = decayHunger(s, now: Date(timeIntervalSince1970: 12 * 60))
    #expect(after.needs.hunger == 3)
}
```

**Property tests** enforce invariants across thousands of random inputs. Hunger is always in `0...4`. `poopCount` is never negative. Evolution never transitions to a species not listed in the current species' candidates.

**Scenario tests** run 24-hour care scripts at full simulated speed by handing `tick` a sequence of `now` values. "If I never clean and never feed, the pet is dead by hour 18." "If I clean every poop and feed every 4 hours, the pet evolves on schedule."

**Golden tests** lock down statistical distributions. Run the evolution chooser 10,000 times against a fixed seed, build a histogram, compare against a checked-in expected histogram. This is what catches "I tweaked one multiplier and broke the whole evolution tree" before it ships. The golden file is human-readable, lives in the test bundle, and gets updated deliberately when the design changes.

**A single performance test** keeps the catch-up honest: a 24-hour `tick` from a cold state should complete in under 50 ms on a mid-range device. If it doesn't, you've stopped batching and started iterating.

The headline payoff: not one of these tests imports SwiftUI, instantiates a view, or runs on the main actor. They run in milliseconds, in parallel, on every push.

## Wiring SwiftUI without leaking

The whole point is for this section to be small. SwiftUI gets *one* place to touch `SimCore`: a thin `@Observable` adapter that owns the `PetState`, exposes intent methods, and pumps `tick(now:)` from a `.task` modifier.

```swift
@MainActor
@Observable
final class PetSession {
    private(set) var state: PetState
    private let store: any Store

    init(store: any Store) throws {
        self.store = store
        self.state = try store.load().active
    }

    func run() async {
        while !Task.isCancelled {
            state = SimulationRules.tick(state, now: .now)
            try? store.save(state)
            try? await Task.sleep(for: .seconds(1))
        }
    }

    func feed(_ kind: FoodKind) {
        state = SimulationRules.feed(state, kind: kind, now: .now)
    }

    func clean() {
        state = SimulationRules.clean(state, now: .now)
    }
}
```

```swift
struct PetView: View {
    @State private var session: PetSession

    var body: some View {
        VStack {
            SpriteView(species: session.state.species, stage: session.state.stage)
            HeartsRow(needs: session.state.needs)
            ActionBar(onFeed: { session.feed(.meat) }, onClean: session.clean)
        }
        .task { await session.run() }
    }
}
```

This adapter is the *only* file that has to change when SwiftUI's lifecycle APIs change again next WWDC. The rules don't. The save format doesn't. The link protocol doesn't. The thing that has to be correct is the part that's easiest to test, and the thing that has to be pretty is the part that's allowed to churn.

## What this pattern is and isn't

This isn't a game engine. There's no scene graph, no physics, no shaders. SpriteKit and GameplayKit solve different problems and they solve them well — if you need pathfinding or a particle system, reach for them.

What this pattern *is* is a way to write the kind of slow, persistent, rule-driven simulation that lives underneath a lot of apps that don't look like games at all:

- Idle and incremental games
- Habit trackers with streak math
- Garden / plant care apps
- Anything with a cooldown, a growth window, or a wall-clock-driven state machine
- Business-rule engines where replay and audit matter

The cost is upfront discipline. No `Date()` in rules. No SwiftUI imports in `SimCore`. Every random call takes an `inout` PRNG. Every save is versioned from day one.

The payoff is a codebase where the part that has to be correct is small, pure, fast to test, and indifferent to whatever Apple ships in June. You can rip out the UI and rewrite it three times. The pet keeps growing.
