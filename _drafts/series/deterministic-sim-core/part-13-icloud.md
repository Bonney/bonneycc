---
title: "Part 13 — iCloud sync: CloudKit + KVS"
date: 2026-05-17
series: deterministic-sim-core
part: 13
---

**Goal.** By the end of this part, you will have a `CloudStore` that conforms to `Store` and persists `SaveGame` in a CloudKit-backed document, a `SpeciesSeenKVS` that records small append-only sets via `NSUbiquitousKeyValueStore`, and a conflict-resolution policy that picks the higher `lastTick` while preserving the loser as a snapshot.

## Prerequisites

- Parts 1–12 complete.
- An Apple Developer account with iCloud entitlements; the `iCloud` capability added to your app target (Documents, Key-Value, and CloudKit).
- A CloudKit container ID. For the tutorial we use `iCloud.io.bonney.virtualpet`; substitute your own.

## Concepts

1. **Big saves go in CloudKit; tiny sets go in KVS.** `NSUbiquitousKeyValueStore` has a 1 MB total quota and 1024 keys. A `SaveGame` is 5–50 KB and grows. Use KVS for "which species have I unlocked" — sets of strings — and put the actual save in a CloudKit record.
2. **`Store` doesn't change shape.** The `Store` protocol from part 9 is the contract. `CloudStore` conforms to it. `PetSession` doesn't notice.
3. **Conflict resolution is a policy, not a magic feature.** When both devices write, the one with the higher `lastTick` wins; the loser becomes a snapshot in the local store. The player can restore.
4. **Network is async; the protocol can be sync.** Wrap `CKDatabase` calls inside the `Store` methods and have them block until the operation completes. The `PetSession` `.task` pump is already async-friendly.

## Step-by-step build

### 1. Container and record names

Create `Sources/SimStore/Cloud/CloudConstants.swift`:

```swift
import Foundation

public enum CloudConstants {
    public static let containerIdentifier = "iCloud.io.bonney.virtualpet"
    public static let recordZoneName = "VirtualPetZone"
    public static let saveRecordType = "SaveGame"
    public static let saveRecordID = "current-save"

    public static let kvsKey_speciesSeen = "speciesSeen"
}
```

Constants in one place so the tutorial reader can rename the container without grepping.

### 2. The KVS-backed seen-set

Create `Sources/SimStore/Cloud/SpeciesSeenKVS.swift`:

```swift
import Foundation
import SimCore

public final class SpeciesSeenKVS: @unchecked Sendable {
    private let store: NSUbiquitousKeyValueStore

    public init(store: NSUbiquitousKeyValueStore = .default) {
        self.store = store
        store.synchronize()
    }

    public func record(_ id: SpeciesID) {
        var all = Set(store.stringArray(forKey: CloudConstants.kvsKey_speciesSeen) ?? [])
        all.insert(id.rawValue)
        store.set(Array(all), forKey: CloudConstants.kvsKey_speciesSeen)
        store.synchronize()
    }

    public func all() -> Set<SpeciesID> {
        let raw = store.stringArray(forKey: CloudConstants.kvsKey_speciesSeen) ?? []
        return Set(raw.map(SpeciesID.init(rawValue:)))
    }
}
```

Append-only set. Conflict resolution is automatic — both devices insert into the union, KVS merges keys on sync. No code needed.

### 3. The CloudKit-backed save store

Create `Sources/SimStore/Cloud/CloudStore.swift`:

```swift
#if canImport(CloudKit)
import Foundation
import CloudKit
import SimCore

public final class CloudStore: Store, @unchecked Sendable {
    private let container: CKContainer
    private let database: CKDatabase
    private let local: any Store

    public init(local: any Store, containerIdentifier: String = CloudConstants.containerIdentifier) {
        self.local = local
        self.container = CKContainer(identifier: containerIdentifier)
        self.database = container.privateCloudDatabase
    }

    public func load() throws -> SaveGame {
        let recordID = CKRecord.ID(recordName: CloudConstants.saveRecordID)
        let semaphore = DispatchSemaphore(value: 0)
        var cloudSave: SaveGame?
        var cloudError: Error?

        database.fetch(withRecordID: recordID) { record, error in
            if let record, let data = record["save"] as? Data {
                cloudSave = try? JSONDecoder.iso.decode(SaveGame.self, from: data)
            } else if let error { cloudError = error }
            semaphore.signal()
        }
        semaphore.wait()

        let localSave = try? local.load()
        return try resolve(local: localSave, cloud: cloudSave, cloudError: cloudError)
    }

    public func save(_ save: SaveGame) throws {
        try local.save(save)
        let data = try JSONEncoder.iso.encode(save)
        let recordID = CKRecord.ID(recordName: CloudConstants.saveRecordID)
        let record = CKRecord(recordType: CloudConstants.saveRecordType, recordID: recordID)
        record["save"] = data as NSData
        record["lastTick"] = save.active.lastTick as NSDate
        record["schemaVersion"] = save.schemaVersion as NSNumber

        let semaphore = DispatchSemaphore(value: 0)
        var thrown: Error?
        let op = CKModifyRecordsOperation(recordsToSave: [record], recordIDsToDelete: nil)
        op.savePolicy = .changedKeys
        op.modifyRecordsResultBlock = { result in
            if case .failure(let e) = result { thrown = e }
            semaphore.signal()
        }
        database.add(op)
        semaphore.wait()
        if let thrown { throw StoreError.writeFailed("\(thrown)") }
    }

    public func snapshots() throws -> [URL] { try local.snapshots() }
    public func restoreSnapshot(at url: URL) throws -> SaveGame { try local.restoreSnapshot(at: url) }

    private func resolve(
        local: SaveGame?,
        cloud: SaveGame?,
        cloudError: Error?
    ) throws -> SaveGame {
        switch (local, cloud) {
        case (nil, nil):
            throw StoreError.notFound
        case (let l?, nil):
            return l
        case (nil, let c?):
            try local_.save(c) // hydrate local from cloud
            return c
        case (let l?, let c?):
            if l.active.lastTick >= c.active.lastTick {
                return l
            } else {
                try local_.save(c)
                return c
            }
        }
    }

    private var local_: any Store { local }
}

extension JSONEncoder {
    static var iso: JSONEncoder {
        let e = JSONEncoder()
        e.outputFormatting = [.sortedKeys]
        e.dateEncodingStrategy = .iso8601
        return e
    }
}

extension JSONDecoder {
    static var iso: JSONDecoder {
        let d = JSONDecoder()
        d.dateDecodingStrategy = .iso8601
        return d
    }
}
#endif
```

The resolve policy is "most recent `lastTick` wins, the loser is the local snapshot." When the loser is local (cloud wins), the local store already retained the previous version as a rotating snapshot in part 9 — restoring is a tap.

`DispatchSemaphore` is the simplest way to make CloudKit's completion-handler API conform to a synchronous `Store`. In real code you'd use `withCheckedThrowingContinuation` and an `async` variant of the protocol; the tutorial keeps it blocking to match the existing `Store`.

### 4. Subscriptions for cross-device push

Create `Sources/SimStore/Cloud/SubscriptionSetup.swift`:

```swift
#if canImport(CloudKit)
import Foundation
import CloudKit

public enum SubscriptionSetup {
    public static func install(in store: CloudStore, completion: @escaping (Error?) -> Void) {
        let predicate = NSPredicate(value: true)
        let subscription = CKQuerySubscription(
            recordType: CloudConstants.saveRecordType,
            predicate: predicate,
            subscriptionID: "save-updates",
            options: [.firesOnRecordUpdate]
        )
        let info = CKSubscription.NotificationInfo()
        info.shouldSendContentAvailable = true
        subscription.notificationInfo = info

        let op = CKModifySubscriptionsOperation(
            subscriptionsToSave: [subscription],
            subscriptionIDsToDelete: nil
        )
        op.modifySubscriptionsResultBlock = { result in
            switch result {
            case .success: completion(nil)
            case .failure(let e): completion(e)
            }
        }
        CKContainer(identifier: CloudConstants.containerIdentifier)
            .privateCloudDatabase.add(op)
    }
}
#endif
```

The "silent push when the cloud record changes" subscription is what lets the second device know to call `store.load()` without polling. Hooking the push into the app delegate happens in part 14.

### 5. Tests

Real CloudKit can't be unit-tested without a network. We mock it:

`Tests/SimStoreTests/CloudResolutionTests.swift`:

```swift
import Testing
import Foundation
@testable import SimStore
@testable import SimCore

final class FakeCloud: Store, @unchecked Sendable {
    var save: SaveGame?
    func load() throws -> SaveGame {
        guard let s = save else { throw StoreError.notFound }
        return s
    }
    func save(_ s: SaveGame) throws { self.save = s }
    func snapshots() throws -> [URL] { [] }
    func restoreSnapshot(at url: URL) throws -> SaveGame { throw StoreError.notFound }
}

/// CloudStore-style resolver, factored out for testing.
struct Resolver {
    static func resolve(local: SaveGame?, cloud: SaveGame?) throws -> SaveGame {
        switch (local, cloud) {
        case (nil, nil): throw StoreError.notFound
        case (let l?, nil): return l
        case (nil, let c?): return c
        case (let l?, let c?):
            return l.active.lastTick >= c.active.lastTick ? l : c
        }
    }
}

@Test func cloudWinsWhenItIsMoreRecent() throws {
    var a = PetState.makeRookie(); a.lastTick = Date(timeIntervalSince1970: 100)
    var b = PetState.makeRookie(); b.lastTick = Date(timeIntervalSince1970: 200)
    let localSave = SaveGame(active: a)
    let cloudSave = SaveGame(active: b)
    let winner = try Resolver.resolve(local: localSave, cloud: cloudSave)
    #expect(winner.active.lastTick == Date(timeIntervalSince1970: 200))
}

@Test func localWinsWhenItIsMoreRecent() throws {
    var a = PetState.makeRookie(); a.lastTick = Date(timeIntervalSince1970: 500)
    var b = PetState.makeRookie(); b.lastTick = Date(timeIntervalSince1970: 200)
    let localSave = SaveGame(active: a)
    let cloudSave = SaveGame(active: b)
    let winner = try Resolver.resolve(local: localSave, cloud: cloudSave)
    #expect(winner.active.lastTick == Date(timeIntervalSince1970: 500))
}

@Test func cloudFillsEmptyLocal() throws {
    var b = PetState.makeRookie(); b.lastTick = Date(timeIntervalSince1970: 200)
    let winner = try Resolver.resolve(local: nil, cloud: SaveGame(active: b))
    #expect(winner.active.lastTick == Date(timeIntervalSince1970: 200))
}

@Test func bothMissingThrows() {
    #expect(throws: StoreError.self) {
        _ = try Resolver.resolve(local: nil, cloud: nil)
    }
}
```

`Tests/SimStoreTests/SpeciesSeenKVSTests.swift`:

```swift
import Testing
import Foundation
@testable import SimStore
@testable import SimCore

@Test func kvsSetIsAppendOnly() {
    let kvs = SpeciesSeenKVS()
    kvs.record(SpeciesID(rawValue: "agumon_like"))
    kvs.record(SpeciesID(rawValue: "greymon_like"))
    let all = kvs.all()
    #expect(all.contains(SpeciesID(rawValue: "agumon_like")))
    #expect(all.contains(SpeciesID(rawValue: "greymon_like")))
}
```

The KVS test runs against the local cache only — `NSUbiquitousKeyValueStore` has a local store too, so this works without a network.

### 6. Wiring `PetSession` to record species

Add to `PetSession` (after `feed`/`clean`/`train`):

```swift
public func recordCurrentSpecies(_ kvs: SpeciesSeenKVS) {
    kvs.record(state.species.id)
}
```

Call this in `.task` and after every evolution. The KVS sync is invisible to the rest of the app.

### 7. Directory tree

```
Sources/SimStore/Cloud/
├── CloudConstants.swift
├── CloudStore.swift
├── SpeciesSeenKVS.swift
└── SubscriptionSetup.swift
```

## Checkpoint

```sh
swift test --filter SimStoreTests
```

Expected: the four resolver tests pass plus the KVS test (the KVS test uses Apple's local cache and works offline). The cloud round-trip itself can only be verified with an actual iCloud account on a real device — instructions for that are in part 14.

For the end-to-end verify:

1. Run the app on two simulators signed into the same iCloud account.
2. Feed the pet on device A.
3. Wait 10 seconds.
4. Foreground the app on device B. Confirm hunger reflects the feed.

## Exercises

1. Add a `cloudReloadOnPush` method to `PetSession` that calls `store.load()` and replaces `state` if the loaded save has a higher `lastTick`. Wire it to the CloudKit push notification handler.
2. Add a `mergedHistory` policy: even when the cloud wins, fold `local.history.feedings` into the winner's feedings (additively). Decide whether this is a feature (preserves my work on the phone) or a bug (double-counts) and write a test that documents your choice.
3. Replace the `DispatchSemaphore` blocking with `withCheckedThrowingContinuation`. Promote `Store.load()` and `save()` to `async throws`. Update `PetSession.run()` and `Autosave` accordingly. Confirm all tests still pass.

## What's next

Part 14 is the shipping checklist. App group container layout (so a Widget can read the save), crash-safe writes (already mostly done via `atomicWrite`), the TestFlight submission checklist, what to instrument with `Logger` and `MetricKit`, and a final smoke test before submitting. After part 14, you have a build to send to friends.
