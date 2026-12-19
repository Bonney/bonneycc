---
title: "Part 12 — SimLink: deterministic lockstep battles"
date: 2026-05-17
series: deterministic-sim-core
part: 12
---

**Goal.** By the end of this part, you will have a `BattleEngine` in `SimCore` that runs identical battle ticks given identical inputs, a `SimLink` transport that exchanges seeds and inputs over MultipeerConnectivity, and a state-hash check that detects desync (or cheating) at the end of every round.

## Prerequisites

- Parts 1–11 complete.
- Two iOS devices (or one device and the Simulator on the same Wi-Fi network) for end-to-end testing. The unit tests in this part work without a network.

## Concepts

1. **Lockstep is free if determinism is in place.** Both devices run the same `SimCore` battle code. They never send state; they send inputs. If they ever disagree, somebody has a bug.
2. **The shared seed is XOR of both sides' seeds.** Neither side can predict the result before the other commits. This is the simplest possible cryptographic-flavored move that makes "I cheated on my seed" not work.
3. **The state-hash check is anti-cheat.** After each volley, both devices hash their resulting battle state and exchange the hash. Mismatched hashes mean somebody is lying.
4. **Transport is replaceable.** MultipeerConnectivity, GameKit, BLE, web sockets — `SimLink` is the only file that knows which. `SimCore` sees `(seed, input)` pairs.

## Step-by-step build

### 1. The battle types in `SimCore`

Create `Sources/SimCore/Battle/BattleTypes.swift`:

```swift
import Foundation

public struct BattleState: Codable, Equatable, Sendable {
    public var round: Int
    public var attacker: Combatant
    public var defender: Combatant
    public var rng: SplitMix64
    public var log: [BattleEvent]
    public var winner: Side?

    public enum Side: String, Codable, Sendable { case attacker, defender }

    public init(
        round: Int = 0,
        attacker: Combatant,
        defender: Combatant,
        rng: SplitMix64,
        log: [BattleEvent] = [],
        winner: Side? = nil
    ) {
        self.round = round
        self.attacker = attacker
        self.defender = defender
        self.rng = rng
        self.log = log
        self.winner = winner
    }
}

public struct Combatant: Codable, Equatable, Sendable {
    public var id: CreatureID
    public var species: SpeciesID
    public var hp: Int
    public var attack: Int
    public var defense: Int
    public var speed: Int

    public init(from state: PetState) {
        self.id = state.id
        self.species = state.species.id
        self.hp = state.stats.hp
        self.attack = state.stats.attack
        self.defense = state.stats.defense
        self.speed = state.stats.speed
    }
}

public enum BattleInput: Codable, Equatable, Sendable {
    case strike
    case guardUp
    case rest
}

public enum BattleEvent: Codable, Equatable, Sendable {
    case rolled(side: BattleState.Side, action: BattleInput, damage: Int)
    case ended(winner: BattleState.Side)
}
```

The battle is its own little simulation — same value-types-and-pure-functions discipline as the pet itself.

### 2. The battle engine

Create `Sources/SimCore/Battle/BattleEngine.swift`:

```swift
import Foundation

public enum BattleEngine {
    public static func makeInitialState(
        attacker: PetState,
        defender: PetState,
        sharedSeed: UInt64
    ) -> BattleState {
        BattleState(
            attacker: Combatant(from: attacker),
            defender: Combatant(from: defender),
            rng: SplitMix64(seed: sharedSeed)
        )
    }

    public static func step(
        _ state: BattleState,
        attackerInput: BattleInput,
        defenderInput: BattleInput
    ) -> BattleState {
        var s = state
        guard s.winner == nil else { return s }
        s.round += 1

        let attackerFaster = s.attacker.speed >= s.defender.speed
        if attackerFaster {
            apply(&s, side: .attacker, input: attackerInput, target: \.defender)
            if s.defender.hp > 0 {
                apply(&s, side: .defender, input: defenderInput, target: \.attacker)
            }
        } else {
            apply(&s, side: .defender, input: defenderInput, target: \.attacker)
            if s.attacker.hp > 0 {
                apply(&s, side: .attacker, input: attackerInput, target: \.defender)
            }
        }

        if s.attacker.hp <= 0 {
            s.winner = .defender
            s.log.append(.ended(winner: .defender))
        } else if s.defender.hp <= 0 {
            s.winner = .attacker
            s.log.append(.ended(winner: .attacker))
        }
        return s
    }

    private static func apply(
        _ s: inout BattleState,
        side: BattleState.Side,
        input: BattleInput,
        target: WritableKeyPath<BattleState, Combatant>
    ) {
        let sourcePath: WritableKeyPath<BattleState, Combatant> =
            (side == .attacker) ? \.attacker : \.defender
        let source = s[keyPath: sourcePath]
        switch input {
        case .strike:
            let base = max(0, source.attack - s[keyPath: target].defense)
            let roll = Int.random(in: 0...3, using: &s.rng)
            let damage = base + roll
            s[keyPath: target].hp = max(0, s[keyPath: target].hp - damage)
            s.log.append(.rolled(side: side, action: .strike, damage: damage))
        case .guardUp:
            s[keyPath: sourcePath].defense += 1
            s.log.append(.rolled(side: side, action: .guardUp, damage: 0))
        case .rest:
            s[keyPath: sourcePath].hp = min(source.hp + 1, source.hp + 2)
            s.log.append(.rolled(side: side, action: .rest, damage: 0))
        }
    }

    public static func stateHash(_ state: BattleState) -> UInt64 {
        let data = try! JSONEncoder().encode(state)
        var h: UInt64 = 1469598103934665603
        for byte in data {
            h ^= UInt64(byte)
            h &*= 1099511628211
        }
        return h
    }
}
```

`stateHash` is FNV-1a on the JSON encoding. Cryptographic strength isn't needed — what matters is that two identical states hash identically across devices, and FNV-1a does that with deterministic byte ordering thanks to the `[.sortedKeys]` option (set in part 9's encoder; add it here if your encoder differs).

### 3. Lockstep tests inside `SimCore`

`Tests/SimCoreTests/BattleLockstepTests.swift`:

```swift
import Testing
import Foundation
@testable import SimCore

private func twoCombatants(seed: UInt64) -> (PetState, PetState) {
    var a = PetState.makeRookie(seed: seed)
    var b = PetState.makeRookie(seed: seed &+ 1)
    a.stats.hp = 20; b.stats.hp = 20
    a.stats.attack = 5; b.stats.attack = 5
    a.stats.defense = 2; b.stats.defense = 2
    return (a, b)
}

@Test func sameSharedSeedSameOutcome() {
    let (a, b) = twoCombatants(seed: 1)
    let stateA = BattleEngine.makeInitialState(attacker: a, defender: b, sharedSeed: 999)
    let stateB = BattleEngine.makeInitialState(attacker: a, defender: b, sharedSeed: 999)
    let r1 = BattleEngine.step(stateA, attackerInput: .strike, defenderInput: .strike)
    let r2 = BattleEngine.step(stateB, attackerInput: .strike, defenderInput: .strike)
    #expect(r1 == r2)
    #expect(BattleEngine.stateHash(r1) == BattleEngine.stateHash(r2))
}

@Test func differentSharedSeedsDifferentRolls() {
    let (a, b) = twoCombatants(seed: 1)
    let s1 = BattleEngine.makeInitialState(attacker: a, defender: b, sharedSeed: 1)
    let s2 = BattleEngine.makeInitialState(attacker: a, defender: b, sharedSeed: 2)
    let r1 = BattleEngine.step(s1, attackerInput: .strike, defenderInput: .strike)
    let r2 = BattleEngine.step(s2, attackerInput: .strike, defenderInput: .strike)
    #expect(BattleEngine.stateHash(r1) != BattleEngine.stateHash(r2))
}

@Test func battleEventuallyEnds() {
    let (a, b) = twoCombatants(seed: 1)
    var s = BattleEngine.makeInitialState(attacker: a, defender: b, sharedSeed: 7)
    for _ in 0..<200 where s.winner == nil {
        s = BattleEngine.step(s, attackerInput: .strike, defenderInput: .strike)
    }
    #expect(s.winner != nil)
}
```

These tests don't touch the network. They confirm the battle engine is deterministic and terminates. The transport tests come next.

### 4. The link transport — protocol-shaped

Create `Sources/SimLink/Transport/Transport.swift`:

```swift
import Foundation

public protocol Transport: Sendable {
    func send(_ data: Data) async throws
    func receive() async throws -> Data
}
```

A two-method protocol. Production uses MultipeerConnectivity. Tests use an in-memory `PairedTransport` that pipes one transport's `send` into the other's `receive`.

### 5. The handshake and lockstep loop

Create `Sources/SimLink/Battle/LinkBattle.swift`:

```swift
import Foundation
import SimCore

public enum LinkBattleError: Error {
    case handshakeFailed
    case desync(localHash: UInt64, remoteHash: UInt64, round: Int)
    case decode(String)
}

public enum Role: Sendable { case host, guest }

public struct LinkBattle: Sendable {
    public let transport: any Transport
    public let role: Role

    public init(transport: any Transport, role: Role) {
        self.transport = transport
        self.role = role
    }

    /// Exchanges seeds and returns the agreed shared seed.
    public func handshake(localSeed: UInt64) async throws -> UInt64 {
        var localBytes = withUnsafeBytes(of: localSeed.littleEndian) { Data($0) }
        try await transport.send(localBytes)
        let remoteData = try await transport.receive()
        guard remoteData.count == 8 else { throw LinkBattleError.handshakeFailed }
        let remoteSeed = remoteData.withUnsafeBytes {
            $0.loadUnaligned(as: UInt64.self).littleEndian
        }
        _ = localBytes // silence unused warning in some compilers
        return localSeed ^ remoteSeed
    }

    /// One round: send local input, receive remote input, step, exchange hash.
    public func stepRound(
        state: BattleState,
        localInput: BattleInput
    ) async throws -> BattleState {
        try await transport.send(encode(localInput))
        let remoteData = try await transport.receive()
        let remoteInput = try decode(remoteData)
        let (attackerInput, defenderInput): (BattleInput, BattleInput) =
            (role == .host) ? (localInput, remoteInput) : (remoteInput, localInput)

        let next = BattleEngine.step(
            state,
            attackerInput: attackerInput,
            defenderInput: defenderInput
        )

        let localHash = BattleEngine.stateHash(next)
        try await transport.send(
            withUnsafeBytes(of: localHash.littleEndian) { Data($0) }
        )
        let remoteHashData = try await transport.receive()
        guard remoteHashData.count == 8 else {
            throw LinkBattleError.decode("hash size")
        }
        let remoteHash = remoteHashData.withUnsafeBytes {
            $0.loadUnaligned(as: UInt64.self).littleEndian
        }
        if localHash != remoteHash {
            throw LinkBattleError.desync(
                localHash: localHash, remoteHash: remoteHash, round: next.round
            )
        }
        return next
    }

    private func encode(_ input: BattleInput) -> Data {
        let byte: UInt8
        switch input {
        case .strike:   byte = 1
        case .guardUp:  byte = 2
        case .rest:     byte = 3
        }
        return Data([byte])
    }

    private func decode(_ data: Data) throws -> BattleInput {
        guard data.count == 1 else { throw LinkBattleError.decode("input size") }
        switch data[0] {
        case 1: return .strike
        case 2: return .guardUp
        case 3: return .rest
        default: throw LinkBattleError.decode("unknown input \(data[0])")
        }
    }
}
```

The shape: handshake yields the shared seed; `stepRound` is the per-volley dance — input out, input in, step, hash out, hash in, compare. A desync throws. Six round-trips per turn is fine on Wi-Fi.

### 6. The paired in-memory transport for tests

Create `Tests/SimLinkTests/PairedTransport.swift`:

```swift
import Foundation
@testable import SimLink

actor MailBox {
    private var queue: [Data] = []
    private var waiters: [CheckedContinuation<Data, Error>] = []

    func send(_ data: Data) {
        if let w = waiters.first {
            waiters.removeFirst()
            w.resume(returning: data)
        } else {
            queue.append(data)
        }
    }

    func receive() async throws -> Data {
        if !queue.isEmpty { return queue.removeFirst() }
        return try await withCheckedThrowingContinuation { c in
            waiters.append(c)
        }
    }
}

final class PairedTransport: Transport, @unchecked Sendable {
    let out: MailBox
    let `in`: MailBox

    init(out: MailBox, in: MailBox) {
        self.out = out
        self.in = `in`
    }

    func send(_ data: Data) async throws { await out.send(data) }
    func receive() async throws -> Data { try await `in`.receive() }

    static func pair() -> (PairedTransport, PairedTransport) {
        let a = MailBox()
        let b = MailBox()
        return (PairedTransport(out: a, in: b), PairedTransport(out: b, in: a))
    }
}
```

`MailBox` is the tiny actor that makes `send`/`receive` symmetric without a real network. Tests run in milliseconds.

### 7. The lockstep test

`Tests/SimLinkTests/LinkBattleTests.swift`:

```swift
import Testing
import Foundation
@testable import SimLink
@testable import SimCore

@Test func twoTransportsAgreeOnBattleOutcome() async throws {
    let (tA, tB) = PairedTransport.pair()
    let host  = LinkBattle(transport: tA, role: .host)
    let guest = LinkBattle(transport: tB, role: .guest)

    async let agreedHost  = host.handshake(localSeed: 1234)
    async let agreedGuest = guest.handshake(localSeed: 5678)
    let (sh, sg) = try await (agreedHost, agreedGuest)
    #expect(sh == sg)

    var a = PetState.makeRookie(seed: 1); a.stats.hp = 12; a.stats.attack = 5
    var b = PetState.makeRookie(seed: 2); b.stats.hp = 12; b.stats.attack = 5
    var hostState  = BattleEngine.makeInitialState(attacker: a, defender: b, sharedSeed: sh)
    var guestState = BattleEngine.makeInitialState(attacker: a, defender: b, sharedSeed: sg)

    for round in 1...20 where hostState.winner == nil {
        async let h = host.stepRound(state: hostState, localInput: .strike)
        async let g = guest.stepRound(state: guestState, localInput: .strike)
        let (next1, next2) = try await (h, g)
        hostState = next1
        guestState = next2
        #expect(next1 == next2, "round \(round) diverged")
    }
    #expect(hostState.winner != nil)
    #expect(hostState == guestState)
}

@Test func desyncRaisesError() async throws {
    let (tA, tB) = PairedTransport.pair()
    let host  = LinkBattle(transport: tA, role: .host)
    let guest = LinkBattle(transport: tB, role: .guest)

    async let _h = host.handshake(localSeed: 1)
    async let _g = guest.handshake(localSeed: 2)
    _ = try await (_h, _g)

    let a = PetState.makeRookie(seed: 1)
    let b = PetState.makeRookie(seed: 2)
    let sH = BattleEngine.makeInitialState(attacker: a, defender: b, sharedSeed: 3)
    var sG = sH
    sG.attacker.hp = 99 // tamper

    async let hostRound  = host.stepRound(state: sH, localInput: .strike)
    async let guestRound = guest.stepRound(state: sG, localInput: .strike)

    do {
        _ = try await (hostRound, guestRound)
        Issue.record("Expected desync")
    } catch let LinkBattleError.desync(local, remote, _) {
        #expect(local != remote)
    } catch {
        Issue.record("Unexpected error: \(error)")
    }
}
```

The first test is the success case. The second confirms that an honest player whose opponent tampered with their state will *see* the disagreement, not silently accept the cheater's outcome.

### 8. The MultipeerConnectivity transport (Apple-platforms only)

Create `Sources/SimLink/Transport/MultipeerTransport.swift`:

```swift
#if canImport(MultipeerConnectivity)
import Foundation
import MultipeerConnectivity

public final class MultipeerTransport: NSObject, Transport, @unchecked Sendable {
    private let session: MCSession
    private let peer: MCPeerID
    private var pending: [Data] = []
    private var waiters: [CheckedContinuation<Data, Error>] = []
    private let lock = NSLock()

    public init(peer: MCPeerID, session: MCSession) {
        self.peer = peer
        self.session = session
        super.init()
        session.delegate = self
    }

    public func send(_ data: Data) async throws {
        guard let other = session.connectedPeers.first else {
            throw LinkBattleError.handshakeFailed
        }
        try session.send(data, toPeers: [other], with: .reliable)
    }

    public func receive() async throws -> Data {
        try await withCheckedThrowingContinuation { c in
            lock.lock()
            if !pending.isEmpty {
                let d = pending.removeFirst()
                lock.unlock()
                c.resume(returning: d)
            } else {
                waiters.append(c)
                lock.unlock()
            }
        }
    }
}

extension MultipeerTransport: MCSessionDelegate {
    public func session(_ session: MCSession, peer: MCPeerID, didChange state: MCSessionState) {}
    public func session(_ session: MCSession, didReceive data: Data, fromPeer: MCPeerID) {
        lock.lock()
        if let w = waiters.first {
            waiters.removeFirst()
            lock.unlock()
            w.resume(returning: data)
        } else {
            pending.append(data)
            lock.unlock()
        }
    }
    public func session(_ session: MCSession, didReceive stream: InputStream, withName: String, fromPeer: MCPeerID) {}
    public func session(_ session: MCSession, didStartReceivingResourceWithName: String, fromPeer: MCPeerID, with progress: Progress) {}
    public func session(_ session: MCSession, didFinishReceivingResourceWithName: String, fromPeer: MCPeerID, at url: URL?, withError: Error?) {}
}
#endif
```

The `#if canImport(MultipeerConnectivity)` keeps `SimLink` compiling on Linux. The actual matchmaking (`MCAdvertiserAssistant` etc.) is UI-bound and lives in `SimUI`.

### 9. Directory tree

```
Sources/SimCore/Battle/
├── BattleEngine.swift
└── BattleTypes.swift

Sources/SimLink/
├── SimLink.swift
├── Battle/
│   └── LinkBattle.swift
└── Transport/
    ├── MultipeerTransport.swift
    └── Transport.swift
```

## Checkpoint

```sh
swift test
```

Expected: the previous test count plus three `SimCore` battle tests plus two `SimLink` lockstep tests. Both lockstep tests should run in under 100 ms total.

For the end-to-end test: build an iOS app target around `PetView` that adds a "Battle" button. When tapped, present a sheet that uses `MCAdvertiserAssistant` to find a nearby peer, then runs the `LinkBattle` loop. Run on two devices on the same Wi-Fi. The battle resolves identically on both screens.

## Exercises

1. Add input validation: a turn-timeout in `stepRound`. If the remote input doesn't arrive within 10 seconds, throw. Test it with a `SlowTransport` wrapper that delays `receive` by 11 seconds.
2. Implement a "spectator" role that observes both inputs without contributing one. Trivial to add — the spectator doesn't `send` inputs, only consumes `recv` from both peers and runs the engine locally. Confirm the spectator's state matches both players' on every round.
3. Add a battle-replay test: store the seed and the input log, then re-run the engine offline and confirm the resulting state matches. This is the "reproduce a bug report" payoff promised in the essay.

## What's next

Part 13 takes the save format and syncs it across devices. CloudKit-backed `Store` for the actual `SaveGame`, `NSUbiquitousKeyValueStore` for "which species have I seen" sets, and a conflict resolution that picks the higher `lastTick` (most-recent-wins) but preserves the earlier history in a snapshot. After part 13, the player can pick up their pet on the iPad in the kitchen and finish raising it on the iPhone in the office.
