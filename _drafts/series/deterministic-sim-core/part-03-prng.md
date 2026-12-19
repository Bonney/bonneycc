---
title: "Part 3 — Deterministic randomness: SplitMix64 inside the save"
date: 2026-05-17
series: deterministic-sim-core
part: 3
---

**Goal.** By the end of this part, you will have a real `SplitMix64` PRNG conforming to Swift's `RandomNumberGenerator` protocol, seated inside `PetState`, with tests that fail loudly if anyone ever introduces a non-deterministic random call.

## Prerequisites

- Parts 1–2 complete.
- A working mental model of "PRNG state is data, not a side effect."

## Concepts

1. **`SystemRandomNumberGenerator` is poison in `SimCore`.** It reads from the OS entropy pool — not reproducible. Useful for shuffling the home-screen deck, useless for a simulation that needs to replay.
2. **The PRNG lives on `PetState`.** Saving the pet saves the random stream. Loading restores it. There is no other PRNG anywhere in `SimCore`.
3. **Every rule that needs randomness takes the PRNG as `inout`.** Not a property. Not a global. Not `@Environment`. A parameter. If you can't see `using: &rng` at the call site, it's wrong.

## Step-by-step build

### 1. Replace the placeholder with the real PRNG

Delete `Sources/SimCore/Types/PRNGPlaceholder.swift`. Create `Sources/SimCore/PRNG/SplitMix64.swift`:

```swift
import Foundation

public struct SplitMix64: RandomNumberGenerator, Codable, Equatable, Sendable {
    public var state: UInt64

    public init(seed: UInt64) {
        self.state = seed
    }

    public mutating func next() -> UInt64 {
        state &+= 0x9E3779B97F4A7C15
        var z = state
        z = (z ^ (z >> 30)) &* 0xBF58476D1CE4E5B9
        z = (z ^ (z >> 27)) &* 0x94D049BB133111EB
        return z ^ (z >> 31)
    }
}
```

`&+=` and `&*` are Swift's wrapping-arithmetic operators. SplitMix64 relies on overflow being silent; plain `+=` would trap. Conforming to `RandomNumberGenerator` is what unlocks `Int.random(in: 0..<10, using: &rng)` and `Array.shuffled(using: &rng)`.

### 2. Document the rule

Create `Sources/SimCore/PRNG/README.md`:

```markdown
# PRNG rules in SimCore

1. The only RNG type in this module is SplitMix64.
2. `SystemRandomNumberGenerator` is banned in SimCore. Use it in SimUI for
   cosmetic shuffles only.
3. Every function that calls into randomness takes `inout SplitMix64`.
   `Bool.random()` and `Int.random(in:)` (without `using:`) are determinism bugs.
4. Two `PetState` values produced from the same seed and the same input
   sequence must be `==`. This is enforced by tests in this part.
```

The README is not load-bearing for code, but the rule is. Putting it next to the PRNG file makes it visible to anyone grepping for "SplitMix64."

### 3. The two determinism tests

`Tests/SimCoreTests/PRNGDeterminismTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

@Test func sameSeedProducesSameStream() {
    var a = SplitMix64(seed: 42)
    var b = SplitMix64(seed: 42)
    let aSeq = (0..<8).map { _ in a.next() }
    let bSeq = (0..<8).map { _ in b.next() }
    #expect(aSeq == bSeq)
}

@Test func differentSeedsProduceDifferentStreams() {
    var a = SplitMix64(seed: 1)
    var b = SplitMix64(seed: 2)
    #expect(a.next() != b.next())
}

@Test func swiftIntegrationWorks() {
    var rng = SplitMix64(seed: 99)
    let n = Int.random(in: 0..<100, using: &rng)
    #expect((0..<100).contains(n))
}

@Test func arrayShuffleIsReproducible() {
    var a = SplitMix64(seed: 7)
    var b = SplitMix64(seed: 7)
    let xs = Array(1...10)
    let shuffledA = xs.shuffled(using: &a)
    let shuffledB = xs.shuffled(using: &b)
    #expect(shuffledA == shuffledB)
    #expect(shuffledA != xs)
}
```

The four tests cover the four ways someone might accidentally make the PRNG non-deterministic: a bad `next()` implementation, accidentally sharing state across instances, the Swift bridging breaking, or `shuffled(using:)` not actually using the supplied RNG.

### 4. PRNG-in-save round-trip test

`Tests/SimCoreTests/PRNGSerializationTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

@Test func savingAndLoadingPreservesRNGStream() throws {
    var original = PetState.makeRookie(seed: 12345)
    _ = original.rng.next()
    _ = original.rng.next()

    let data = try JSONEncoder().encode(original)
    var reloaded = try JSONDecoder().decode(PetState.self, from: data)

    let nextOriginal = original.rng.next()
    let nextReloaded = reloaded.rng.next()
    #expect(nextOriginal == nextReloaded)
}

@Test func twoIndependentSnapshotsDoNotShareRNGState() {
    var a = PetState.makeRookie(seed: 1)
    var b = a
    _ = a.rng.next()
    let bFirst = b.rng.next()
    #expect(a.rng.state != b.rng.state)
    #expect(bFirst != 0)
}
```

The first test is the one that justifies all of the architectural pain in part 2 — because `PetState` is a value type and `SplitMix64` is `Codable`, saving the pet automatically saves the PRNG, and loading restores it. No extra code.

The second test is subtler: copying a `PetState` copies the PRNG. Mutating one stream doesn't disturb the other. This is what makes "fork the state, run a what-if, throw it away" trivial.

### 5. A linting strategy (no plugin required)

You cannot lint for "don't call `Bool.random()`" in `SimCore` without writing a SwiftSyntax pass. What you *can* do is grep:

`Tests/SimCoreTests/PRNGHygieneTests.swift`:

```swift
import Testing
import Foundation

@Test func simCoreDoesNotUseSystemRandom() throws {
    let here = URL(fileURLWithPath: #filePath)
    let simCore = here
        .deletingLastPathComponent()
        .deletingLastPathComponent()
        .deletingLastPathComponent()
        .appendingPathComponent("Sources/SimCore")

    let banned = [
        "SystemRandomNumberGenerator",
        ".random()",
        "Bool.random",
        "Int.random(in:",
        "Double.random(in:",
    ]

    let fm = FileManager.default
    let enumerator = fm.enumerator(at: simCore, includingPropertiesForKeys: nil)!
    for case let url as URL in enumerator where url.pathExtension == "swift" {
        let src = try String(contentsOf: url, encoding: .utf8)
        for needle in banned {
            if src.contains(needle) && !src.contains("// allow-system-random") {
                Issue.record("SimCore file \(url.lastPathComponent) contains banned token: \(needle)")
            }
        }
    }
}
```

This is a CI-grade hack, not perfect, but it catches the obvious cases. The "Int.random(in:" string only matches calls *without* a `using:` argument because Swift's overload that takes `using:` has `using:` *inside* the parens — `Int.random(in: 0..<10, using: &rng)` still matches the substring. So this test is intentionally over-eager and the `// allow-system-random` opt-out lets you suppress when you know what you're doing. Use it once and you'll feel bad enough to fix it.

### 6. Directory tree

```
Sources/SimCore/
├── SimCore.swift
├── PRNG/
│   ├── README.md
│   └── SplitMix64.swift
└── Types/
    ├── Flags.swift
    ├── History.swift
    ├── Identifiers.swift
    ├── Mode.swift
    ├── Needs.swift
    ├── PetState.swift
    ├── PetState+Make.swift
    ├── Species.swift
    └── Stats.swift
```

(Note: `PRNGPlaceholder.swift` is gone.)

## Checkpoint

```sh
swift test --filter SimCoreTests
```

Expected: thirteen tests passing — the seven from part 2 plus six new ones (four PRNG, two serialization). The hygiene test passes because no `SimCore` source file currently contains the banned tokens.

## Exercises

1. Implement PCG32 as an alternative `RandomNumberGenerator`. Make it a separate type so swapping it requires a single annotation on `PetState`. Confirm the existing tests still pass when you swap the type — only the produced sequences change.
2. Add a test that fixes a seed (say, `1234`) and asserts the first eight `next()` outputs equal a hard-coded list. This is your "the PRNG implementation hasn't changed" canary. If you ever refactor SplitMix64, the test must be updated deliberately.
3. Write a test that intentionally violates the rule (calls `Bool.random()` without a `using:`) inside a new `SimCore` file. Watch `simCoreDoesNotUseSystemRandom` flag it. Delete the file.

## What's next

Part 4 introduces `tick(_:now:)` — the function every part after this one keeps adding rules to. We'll wire `lastTick`, clamp the catch-up to 24 hours, and detect clock tampering, all without writing a single decay rule yet. The decays land in parts 5 and 6, on top of a tick function that already knows how to behave when the user comes back from a month-long trip with their clock set wrong.
