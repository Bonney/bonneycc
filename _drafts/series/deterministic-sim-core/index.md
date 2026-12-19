---
title: "Deterministic Sim Core: A Tutorial Series"
date: 2026-05-17
series: deterministic-sim-core
part: 0
---

This series walks from an empty directory to a shipped virtual pet app — Digimon-style needs, sleep windows, evolution, link battles, iCloud sync — built on a deterministic, UI-agnostic simulation core.

The architecture comes from [the design essay](/posts/2026/05/deterministic-simulation-core-swift.html). This series turns every claim in that essay into something you can compile, test, and ship. No `// ...` elisions. Real Swift, real `swift test` checkpoints, real exercises.

## Preface: why this order

The essay's layer cake is `SimCore → SimLink → SimStore → SimUI` (bottom to top). The build order in this series is not that order. It's:

1. Skeleton — all four packages exist and depend on each other correctly, but are empty.
2. `SimCore` types — the value-typed state tree.
3. `SimCore` PRNG — determinism before any rule that needs it.
4. `SimCore` tick — time as data, before any rule that consumes it.
5. `SimCore` rules — one per part until they're all in.
6. `SimCore` config — YAML, after rules exist to be configured.
7. `SimCore` evolution — the rule that needs PRNG + config + history all together.
8. `SimStore` — persist what we've built.
9. Testing — pull together the unit / property / scenario / golden / perf layers.
10. `SimUI` — the first time SwiftUI is allowed in.
11. `SimLink` — second device, lockstep battles.
12. iCloud — cross-device sync.
13. Shipping — app group, crash-safe writes, TestFlight.

This sequences the architectural commitments from most to least load-bearing. Determinism and tick semantics underwrite everything else, so they come first. SwiftUI comes last because it is the part that's allowed to churn.

## The four cross-cutting rules

These hold in every part. The series refers back to them rather than re-justifying.

1. **No `Date()` inside `SimCore` rules.** `now` is always a parameter. Reading the clock inside a rule is a determinism bug.
2. **No `import SwiftUI` in `SimCore`, `SimStore`, or `SimLink`.** SwiftUI lives in `SimUI` only.
3. **Every random call takes an `inout` PRNG.** `Bool.random()` and `Int.random(in:)` (without `using:`) are determinism bugs. The PRNG state lives on `PetState`, not on a view model or singleton.
4. **Every save is versioned from day one.** `schemaVersion` is on `SaveGame` in part 1's first commit, even when there's only one version.

When the tutorial code violates one of these by accident, it's pointed out explicitly.

## The layer cake

```
┌───────────────────────────────┐
│ SimUI    (SwiftUI, audio)     │  depends on: SimStore, SimLink, SimCore
├───────────────────────────────┤
│ SimStore (autosave, iCloud)   │  depends on: SimCore
├───────────────────────────────┤
│ SimLink  (Multipeer, BLE)     │  depends on: SimCore
├───────────────────────────────┤
│ SimCore  (pure Swift rules)   │  depends on: nothing app-specific
└───────────────────────────────┘
```

`SimCore` compiles for Linux. You can run it from a CLI harness before any UI exists, which is exactly what we do in parts 2–10.

## The parts

1. [Project skeleton](part-01-skeleton.html) — SwiftPM workspace, four library targets, dependency direction enforced by the package manifest.
2. [`SimCore` foundations](part-02-simcore-types.html) — value-typed `PetState`, `Needs`, `Stats`, `Mode`, `Codable`/`Equatable`.
3. [Deterministic randomness](part-03-prng.html) — `SplitMix64`, PRNG inside the save, first seeded test.
4. [Time as data](part-04-tick.html) — the `tick(_:now:)` signature, `lastTick`, the catch-up clamp, clock-tampering detection.
5. [The first rule: hunger decay](part-05-hunger-decay.html) — the pure-function test pattern that every later rule reuses.
6. [The rest of the needs](part-06-needs-rules.html) — happiness, poop scheduling, sleep windows; per-subsystem cadence math.
7. [Config as content](part-07-config-yaml.html) — YAML schema, boot-time parse, table-driven rules.
8. [Evolution](part-08-evolution.html) — weighted sampling, hard constraints, modifier multipliers.
9. [`SimStore`](part-09-simstore.html) — `Codable` save, `schemaVersion`, autosave + 60-second backstop, rotating snapshots, a migration.
10. [Testing in depth](part-10-testing.html) — unit, property, scenario, golden distribution, the single performance test.
11. [`SimUI`](part-11-simui.html) — `@Observable` `PetSession`, `.task`-driven tick pump, the smallest SwiftUI views that exercise the core.
12. [`SimLink`](part-12-simlink.html) — deterministic two-device battle over MultipeerConnectivity, seed exchange, state-hash anti-cheat.
13. [iCloud sync](part-13-icloud.html) — CloudKit document for the save, KVS for small sets, conflict resolution.
14. [Shipping](part-14-shipping.html) — app group container, crash-safe writes, TestFlight checklist, what to instrument.

[Appendix](appendix.html) — full final directory tree, the single `swift test` invocation that runs every test in the series, the complete list of tests.

## Tooling baseline

Pinned across every part:

- **macOS 15** or newer (for Swift 6 toolchain and CloudKit/Multipeer simulator support).
- **Xcode 16.2** or newer.
- **Swift 6.0** with strict concurrency. `swift --version` should report 6.0+.
- **Command line**: `swift`, `swift test`, `swift build`, `git`, a text editor of your choice.
- **One physical iOS device** (any iPhone running iOS 18+) for parts 12 and 14. Multipeer over Wi‑Fi works in the simulator for one peer, but lockstep tests want two real devices.

If you're on Linux, parts 1–10 work end-to-end. Parts 11+ are Apple-platform only.
