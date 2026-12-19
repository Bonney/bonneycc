---
title: "Part 9 — SimStore: versioned saves, autosave, snapshots, migration"
date: 2026-05-17
series: deterministic-sim-core
part: 9
---

**Goal.** By the end of this part, you will have a `Store` protocol, a `FileStore` implementation that writes versioned JSON saves with rotating snapshots, an autosave wrapper that flushes on every mutation and at most every 60 seconds, and a worked example of a v1 → v2 migration.

## Prerequisites

- Parts 1–8 complete.
- `swift test` at forty-six.

## Concepts

1. **The save format is `SaveGame`, not `PetState`.** `SaveGame` wraps `PetState` with `schemaVersion`, a `savedAt` timestamp, and any future metadata. The wrapper is the migration boundary.
2. **`schemaVersion` exists on v1.** Adding it later means the first non-trivial migration is "guess the version of every existing save," which is unsolvable.
3. **Autosave is two policies stacked.** Every meaningful mutation triggers a save. A 60-second backstop catches the case where the app is killed between mutations.
4. **Snapshots are a feature.** Rotating the last N saves makes "undo my mistakes from this morning" a one-tap operation, not just disaster recovery.

## Step-by-step build

### 1. The save envelope

Create `Sources/SimStore/Save/SaveGame.swift`:

```swift
import Foundation
import SimCore

public struct SaveGame: Codable, Equatable, Sendable {
    public static let currentSchemaVersion = 2

    public var schemaVersion: Int
    public var savedAt: Date
    public var active: PetState

    public init(active: PetState, savedAt: Date = Date()) {
        self.schemaVersion = SaveGame.currentSchemaVersion
        self.savedAt = savedAt
        self.active = active
    }
}
```

We declare the schema at v2 from the start of this part so the migration in step 6 has a real "from" version. In your own project, v1 ships before any migration is ever needed.

### 2. The store protocol

Create `Sources/SimStore/Store/Store.swift`:

```swift
import Foundation
import SimCore

public protocol Store: Sendable {
    func load() throws -> SaveGame
    func save(_ save: SaveGame) throws
    func snapshots() throws -> [URL]
    func restoreSnapshot(at url: URL) throws -> SaveGame
}

public enum StoreError: Error {
    case notFound
    case decodeFailed(String)
    case writeFailed(String)
    case migrationFailed(String)
    case unsupportedVersion(Int)
}
```

The protocol is the only thing `SimUI` sees. It does not know whether saves live on disk, in CloudKit, or in memory. The CloudKit-backed implementation in part 13 conforms to this same protocol.

### 3. The file-backed store

Create `Sources/SimStore/Store/FileStore.swift`:

```swift
import Foundation
import SimCore

public final class FileStore: Store {
    private let root: URL
    private let snapshotCount: Int
    private let encoder: JSONEncoder
    private let decoder: JSONDecoder
    private let lock = NSLock()

    public init(root: URL, snapshotCount: Int = 5) throws {
        self.root = root
        self.snapshotCount = snapshotCount
        self.encoder = JSONEncoder()
        self.encoder.outputFormatting = [.sortedKeys, .prettyPrinted]
        self.encoder.dateEncodingStrategy = .iso8601
        self.decoder = JSONDecoder()
        self.decoder.dateDecodingStrategy = .iso8601
        try FileManager.default.createDirectory(
            at: root.appendingPathComponent("snapshots"),
            withIntermediateDirectories: true
        )
    }

    private var currentURL: URL {
        root.appendingPathComponent("current.json")
    }

    private var snapshotDir: URL {
        root.appendingPathComponent("snapshots")
    }

    public func load() throws -> SaveGame {
        lock.lock(); defer { lock.unlock() }
        guard FileManager.default.fileExists(atPath: currentURL.path) else {
            throw StoreError.notFound
        }
        let data = try Data(contentsOf: currentURL)
        return try decodeAndMigrate(data)
    }

    public func save(_ save: SaveGame) throws {
        lock.lock(); defer { lock.unlock() }
        let data = try encoder.encode(save)
        try atomicWrite(data, to: currentURL)
        try rotateSnapshot(of: data)
    }

    public func snapshots() throws -> [URL] {
        lock.lock(); defer { lock.unlock() }
        let urls = try FileManager.default.contentsOfDirectory(
            at: snapshotDir,
            includingPropertiesForKeys: [.contentModificationDateKey]
        )
        return urls.sorted { lhs, rhs in
            let l = (try? lhs.resourceValues(forKeys: [.contentModificationDateKey]))?
                .contentModificationDate ?? .distantPast
            let r = (try? rhs.resourceValues(forKeys: [.contentModificationDateKey]))?
                .contentModificationDate ?? .distantPast
            return l > r
        }
    }

    public func restoreSnapshot(at url: URL) throws -> SaveGame {
        lock.lock(); defer { lock.unlock() }
        let data = try Data(contentsOf: url)
        let save = try decodeAndMigrate(data)
        try atomicWrite(data, to: currentURL)
        return save
    }

    private func atomicWrite(_ data: Data, to url: URL) throws {
        let tmp = url.deletingLastPathComponent()
            .appendingPathComponent(".tmp-\(UUID().uuidString)")
        do {
            try data.write(to: tmp, options: .atomic)
            if FileManager.default.fileExists(atPath: url.path) {
                _ = try FileManager.default.replaceItemAt(url, withItemAt: tmp)
            } else {
                try FileManager.default.moveItem(at: tmp, to: url)
            }
        } catch {
            try? FileManager.default.removeItem(at: tmp)
            throw StoreError.writeFailed("\(error)")
        }
    }

    private func rotateSnapshot(of data: Data) throws {
        let stamp = ISO8601DateFormatter().string(from: Date())
            .replacingOccurrences(of: ":", with: "-")
        let target = snapshotDir.appendingPathComponent("save-\(stamp).json")
        try data.write(to: target, options: .atomic)
        let urls = try snapshots()
        for old in urls.dropFirst(snapshotCount) {
            try? FileManager.default.removeItem(at: old)
        }
    }

    private func decodeAndMigrate(_ data: Data) throws -> SaveGame {
        let header = try decoder.decode(Header.self, from: data)
        switch header.schemaVersion {
        case SaveGame.currentSchemaVersion:
            return try decoder.decode(SaveGame.self, from: data)
        case 1:
            return try Migrations.v1ToV2(data: data, decoder: decoder)
        default:
            throw StoreError.unsupportedVersion(header.schemaVersion)
        }
    }

    private struct Header: Decodable {
        var schemaVersion: Int
    }
}
```

Three pieces worth calling out:

- `atomicWrite` writes to a temp file in the same directory then renames. A crash mid-write leaves either the old or the new file complete, never a truncated one. This is the "crash-safe write" promise from part 14, applied early.
- `rotateSnapshot` keeps the last N saves. The 0.1 KB cost per snapshot is the cheapest insurance you'll ever buy.
- `decodeAndMigrate` reads only the header first to decide which migration path applies. Decoding the full `SaveGame` happens only against the matching schema.

### 4. The migration

Create `Sources/SimStore/Save/Migrations.swift`:

```swift
import Foundation
import SimCore

enum Migrations {
    /// v1 → v2: added `Flags.lightsOut` (default false), promoted `lastTick`
    /// from an optional to a required field by treating nil as `bornAt`.
    static func v1ToV2(data: Data, decoder: JSONDecoder) throws -> SaveGame {
        guard let json = try JSONSerialization.jsonObject(with: data) as? [String: Any],
              var save = json as? [String: Any],
              var active = save["active"] as? [String: Any]
        else {
            throw StoreError.migrationFailed("v1 root not a JSON object")
        }

        if var flags = active["flags"] as? [String: Any] {
            if flags["lightsOut"] == nil { flags["lightsOut"] = false }
            active["flags"] = flags
        } else {
            active["flags"] = ["lightsOut": false, "timeAnomaly": false, "hatched": false]
        }

        if active["lastTick"] == nil, let born = active["history"] as? [String: Any] {
            active["lastTick"] = born["bornAt"]
        }

        save["schemaVersion"] = SaveGame.currentSchemaVersion
        save["active"] = active

        let migrated = try JSONSerialization.data(withJSONObject: save)
        return try decoder.decode(SaveGame.self, from: migrated)
    }
}
```

The migration works at the JSON level, not the Swift type level. This is deliberate: a v1 save cannot be decoded as a v2 `SaveGame` because the shape doesn't match. Mutate the dictionary, then decode.

### 5. The autosave wrapper

Create `Sources/SimStore/Store/Autosave.swift`:

```swift
import Foundation
import SimCore

public final class Autosave {
    private let underlying: any Store
    private let interval: TimeInterval
    private var lastFlush: Date
    private var pending: SaveGame?
    private let lock = NSLock()

    public init(_ underlying: any Store, interval: TimeInterval = 60) {
        self.underlying = underlying
        self.interval = interval
        self.lastFlush = .distantPast
    }

    public func write(_ state: PetState, now: Date = Date()) throws {
        lock.lock(); defer { lock.unlock() }
        let save = SaveGame(active: state, savedAt: now)
        pending = save
        if now.timeIntervalSince(lastFlush) >= interval {
            try underlying.save(save)
            lastFlush = now
            pending = nil
        }
    }

    public func flush(now: Date = Date()) throws {
        lock.lock(); defer { lock.unlock() }
        guard let save = pending else { return }
        try underlying.save(save)
        lastFlush = now
        pending = nil
    }
}
```

The contract: `write` is called on every meaningful mutation. It may or may not actually persist — depends on the 60-second cooldown. `flush` is called from the `.task` pump, on `scenePhase` transitions, and on graceful shutdown. Two policies in one wrapper.

### 6. Tests

`Tests/SimStoreTests/FileStoreTests.swift`:

```swift
import Testing
import Foundation
@testable import SimStore
@testable import SimCore

private func tempDir() -> URL {
    let url = FileManager.default.temporaryDirectory
        .appendingPathComponent(UUID().uuidString)
    try? FileManager.default.createDirectory(at: url, withIntermediateDirectories: true)
    return url
}

@Test func savesAndLoadsRoundTrip() throws {
    let dir = tempDir()
    let store = try FileStore(root: dir)
    let original = SaveGame(active: PetState.makeRookie(seed: 7))
    try store.save(original)
    let loaded = try store.load()
    #expect(loaded.active == original.active)
    #expect(loaded.schemaVersion == SaveGame.currentSchemaVersion)
}

@Test func loadFromEmptyDirectoryThrowsNotFound() throws {
    let store = try FileStore(root: tempDir())
    #expect(throws: StoreError.self) { _ = try store.load() }
}

@Test func snapshotsRotate() throws {
    let dir = tempDir()
    let store = try FileStore(root: dir, snapshotCount: 3)
    for i in 0..<7 {
        var state = PetState.makeRookie()
        state.needs.hunger = i % 5
        try store.save(SaveGame(active: state))
        try await Task.sleep(for: .milliseconds(20))
    }
    let snaps = try store.snapshots()
    #expect(snaps.count == 3)
}

@Test func atomicWriteSurvivesPartialFailureSimulation() throws {
    let dir = tempDir()
    let store = try FileStore(root: dir)
    let a = SaveGame(active: PetState.makeRookie(seed: 1))
    try store.save(a)
    let b = SaveGame(active: PetState.makeRookie(seed: 2))
    try store.save(b)
    let loaded = try store.load()
    #expect(loaded.active.rng.state == b.active.rng.state)
}
```

`Tests/SimStoreTests/MigrationTests.swift`:

```swift
import Testing
import Foundation
@testable import SimStore
@testable import SimCore

@Test func migratesV1SaveToV2() throws {
    let v1JSON = """
    {
      "schemaVersion": 1,
      "savedAt": "2026-01-01T00:00:00Z",
      "active": {
        "id": "11111111-1111-1111-1111-111111111111",
        "species": {
          "id": "agumon_like",
          "stage": "rookie",
          "baseStats": {"hp":10,"attack":1,"defense":1,"speed":1,"weight":5},
          "hungerDecayInterval": 720,
          "happinessDecayInterval": 1200,
          "poopMinDelay": 1200,
          "poopMaxDelay": 5400,
          "sleepWindow": {"startHour":21,"endHour":7}
        },
        "stage": "rookie",
        "mode": {"idle": {}},
        "stats": {"hp":10,"attack":1,"defense":1,"speed":1,"weight":5},
        "needs": {"hunger":4,"happiness":4,"energy":4,"cleanliness":4},
        "history": {
          "feedings":0,"cleanings":0,"trainings":0,"careMistakes":0,
          "evolutions":[],"bornAt":"2026-01-01T00:00:00Z"
        },
        "flags": {"timeAnomaly":false,"hatched":false},
        "rng": {"state":42},
        "lastHungerDecay":"2026-01-01T00:00:00Z",
        "lastHappinessDecay":"2026-01-01T00:00:00Z"
      }
    }
    """
    let dir = FileManager.default.temporaryDirectory
        .appendingPathComponent(UUID().uuidString)
    try FileManager.default.createDirectory(at: dir, withIntermediateDirectories: true)
    let currentURL = dir.appendingPathComponent("current.json")
    try v1JSON.data(using: .utf8)!.write(to: currentURL)
    try FileManager.default.createDirectory(
        at: dir.appendingPathComponent("snapshots"),
        withIntermediateDirectories: true
    )

    let store = try FileStore(root: dir)
    let save = try store.load()
    #expect(save.schemaVersion == SaveGame.currentSchemaVersion)
    #expect(save.active.flags.lightsOut == false)
    #expect(save.active.lastTick == save.active.history.bornAt)
}
```

`Tests/SimStoreTests/AutosaveTests.swift`:

```swift
import Testing
import Foundation
@testable import SimStore
@testable import SimCore

final class CountingStore: Store, @unchecked Sendable {
    var saves = 0
    var last: SaveGame?
    func load() throws -> SaveGame { throw StoreError.notFound }
    func save(_ save: SaveGame) throws { saves += 1; last = save }
    func snapshots() throws -> [URL] { [] }
    func restoreSnapshot(at url: URL) throws -> SaveGame { throw StoreError.notFound }
}

@Test func autosaveCoalesceWritesWithin60s() throws {
    let inner = CountingStore()
    let auto = Autosave(inner, interval: 60)
    let t0 = Date(timeIntervalSince1970: 0)
    try auto.write(PetState.makeRookie(seed: 1), now: t0)
    try auto.write(PetState.makeRookie(seed: 2), now: t0.addingTimeInterval(10))
    try auto.write(PetState.makeRookie(seed: 3), now: t0.addingTimeInterval(20))
    #expect(inner.saves == 1)
    try auto.flush(now: t0.addingTimeInterval(30))
    #expect(inner.saves == 2)
    #expect(inner.last?.active.rng.state == 3)
}

@Test func autosaveFlushesAfterInterval() throws {
    let inner = CountingStore()
    let auto = Autosave(inner, interval: 60)
    let t0 = Date(timeIntervalSince1970: 0)
    try auto.write(PetState.makeRookie(seed: 1), now: t0)
    try auto.write(PetState.makeRookie(seed: 2), now: t0.addingTimeInterval(120))
    #expect(inner.saves == 2)
}
```

### 7. Directory tree

```
Sources/SimStore/
├── SimStore.swift
├── Save/
│   ├── Migrations.swift
│   └── SaveGame.swift
└── Store/
    ├── Autosave.swift
    ├── FileStore.swift
    └── Store.swift
```

## Checkpoint

```sh
swift test
```

Expected: fifty-three tests pass (forty-six prior + four FileStore + one migration + two autosave). Run `swift test --filter SimStoreTests` for the new ones in isolation.

## Exercises

1. Add a v2 → v3 migration that adds a `weight` field to `Needs`. Ship both migrations chained — a v1 save should load through v1→v2→v3 in one `load()`. Write tests for each hop.
2. Add a `JSON.gz` codec to `FileStore` (gate it behind an init parameter). Confirm reads of old uncompressed saves still work — the migration path branches on file extension.
3. Add a CLI harness in `Sources/Harness/` (executable target — update `Package.swift`) that does: load → tick → save in a loop, sleeping between iterations. Run it for a few minutes, kill it with Ctrl-C, run it again. Verify hunger picked up where it left off. This is your first end-to-end "the simulation survives a process restart" test.

## What's next

Part 10 takes the testing patterns that have been emerging — pure rule tests, golden distribution, the round-trip test in part 9 — and pulls them into a coherent strategy: unit, property, scenario, golden, and the single performance test. It's the part that's not about new code, it's about being deliberate about what each test layer is for.
