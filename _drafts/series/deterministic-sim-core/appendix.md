---
title: "Appendix — Final directory, swift test, and the full test list"
date: 2026-05-17
series: deterministic-sim-core
part: 15
---

The reference card for the finished project. Everything you built across parts 1–14, summarized so you can grep instead of remember.

## Final directory tree

```
VirtualPet/
├── Makefile
├── Package.swift
├── Sources/
│   ├── SimCore/
│   │   ├── SimCore.swift
│   │   ├── Battle/
│   │   │   ├── BattleEngine.swift
│   │   │   └── BattleTypes.swift
│   │   ├── Config/
│   │   │   ├── Loader.swift
│   │   │   ├── RawCatalog.swift
│   │   │   └── SpeciesCatalog.swift
│   │   ├── PRNG/
│   │   │   ├── README.md
│   │   │   └── SplitMix64.swift
│   │   ├── Resources/
│   │   │   └── species.yaml
│   │   ├── Rules/
│   │   │   ├── Evolution.swift
│   │   │   ├── Evolution+Modifiers.swift
│   │   │   ├── Happiness.swift
│   │   │   ├── Hunger.swift
│   │   │   ├── Intents.swift
│   │   │   ├── Poop.swift
│   │   │   ├── Sleep.swift
│   │   │   └── WeightedSampling.swift
│   │   ├── Tick/
│   │   │   ├── Tick.swift
│   │   │   └── TickConstants.swift
│   │   └── Types/
│   │       ├── Flags.swift
│   │       ├── History.swift
│   │       ├── Identifiers.swift
│   │       ├── Mode.swift
│   │       ├── Needs.swift
│   │       ├── PetState.swift
│   │       ├── PetState+Make.swift
│   │       ├── Species.swift
│   │       └── Stats.swift
│   ├── SimLink/
│   │   ├── SimLink.swift
│   │   ├── Battle/
│   │   │   └── LinkBattle.swift
│   │   └── Transport/
│   │       ├── MultipeerTransport.swift
│   │       └── Transport.swift
│   ├── SimStore/
│   │   ├── SimStore.swift
│   │   ├── Cloud/
│   │   │   ├── CloudConstants.swift
│   │   │   ├── CloudStore.swift
│   │   │   ├── SpeciesSeenKVS.swift
│   │   │   └── SubscriptionSetup.swift
│   │   ├── Save/
│   │   │   ├── Migrations.swift
│   │   │   └── SaveGame.swift
│   │   └── Store/
│   │       ├── Autosave.swift
│   │       ├── FileStore.swift
│   │       └── Store.swift
│   └── SimUI/
│       ├── SimUI.swift
│       ├── Session/
│       │   └── PetSession.swift
│       └── Views/
│           ├── ActionBar.swift
│           ├── NeedsView.swift
│           ├── PetView.swift
│           └── SpriteView.swift
├── Tests/
│   ├── SimCoreTests/
│   │   ├── BattleLockstepTests.swift
│   │   ├── CatalogLoaderTests.swift
│   │   ├── CatchUpHungerTests.swift
│   │   ├── EvolutionChooserTests.swift
│   │   ├── EvolutionGoldenDistributionTests.swift
│   │   ├── HappinessDecayTests.swift
│   │   ├── HungerDecayTests.swift
│   │   ├── ImportHygieneTests.swift
│   │   ├── IntentsTests.swift
│   │   ├── PerformanceTests.swift
│   │   ├── PetStateRoundTripTests.swift
│   │   ├── PoopDistributionGoldenTests.swift
│   │   ├── PoopScheduleTests.swift
│   │   ├── PRNGDeterminismTests.swift
│   │   ├── PRNGHygieneTests.swift
│   │   ├── PRNGSerializationTests.swift
│   │   ├── PropertyTests.swift
│   │   ├── ScenarioTests.swift
│   │   ├── SimCoreSmokeTests.swift
│   │   ├── SleepWindowTests.swift
│   │   └── TickContractTests.swift
│   ├── SimLinkTests/
│   │   ├── LinkBattleTests.swift
│   │   ├── PairedTransport.swift
│   │   └── SimLinkSmokeTests.swift
│   ├── SimStoreTests/
│   │   ├── AutosaveTests.swift
│   │   ├── CloudResolutionTests.swift
│   │   ├── FileStoreTests.swift
│   │   ├── MigrationTests.swift
│   │   ├── SimStoreSmokeTests.swift
│   │   └── SpeciesSeenKVSTests.swift
│   └── SimUITests/
│       ├── PetSessionTests.swift
│       ├── ShipSmokeTest.swift
│       └── SimUISmokeTests.swift
└── VirtualPet/                  (Xcode app target)
    ├── VirtualPetApp.swift
    ├── Assets.xcassets/
    ├── Debug/CrashSimulator.swift
    ├── Instrumentation/
    │   ├── Metrics.swift
    │   └── Telemetry.swift
    └── VirtualPet.entitlements
```

## Running everything

```sh
swift test --parallel
```

That's it. The whole suite runs in parallel because no test imports SwiftUI, owns a shared store, or relies on the main actor (except where the test itself is annotated `@MainActor`, which Swift Testing handles correctly).

For a faster inner loop:

```sh
make test    # alias for the above
```

For the single performance test only:

```sh
swift test --filter PerformanceTests
```

## The complete test list

Grouped by part. Each test is named exactly as the file declares it (`@Test func name`).

### Part 1 — Skeleton
- `SimCoreSmokeTests`: `simCoreVersionIsSet`
- `SimLinkSmokeTests`: `simLinkVersionIsSet`
- `SimStoreSmokeTests`: `simStoreVersionIsSet`
- `SimUISmokeTests`: `simUIVersionIsSet`

### Part 2 — Foundations
- `PetStateRoundTripTests`: `petStateRoundTripsThroughJSON`
- `PetStateRoundTripTests`: `snapshotEqualityIsValueIdentity`
- `PetStateRoundTripTests`: `modeEnumCarriesAssociatedValues`

### Part 3 — PRNG
- `PRNGDeterminismTests`: `sameSeedProducesSameStream`
- `PRNGDeterminismTests`: `differentSeedsProduceDifferentStreams`
- `PRNGDeterminismTests`: `swiftIntegrationWorks`
- `PRNGDeterminismTests`: `arrayShuffleIsReproducible`
- `PRNGSerializationTests`: `savingAndLoadingPreservesRNGStream`
- `PRNGSerializationTests`: `twoIndependentSnapshotsDoNotShareRNGState`
- `PRNGHygieneTests`: `simCoreDoesNotUseSystemRandom`

### Part 4 — Tick
- `TickContractTests`: `tickWithSameNowDoesNothing`
- `TickContractTests`: `tickAdvancesLastTick`
- `TickContractTests`: `tickClampsCatchUpToTwentyFourHours`
- `TickContractTests`: `tickDetectsBackwardsClock`
- `TickContractTests`: `smallBackwardsDriftIsNotAnomaly`
- `TickContractTests`: `backwardsTickDoesNotAdvanceLastTick`

### Part 5 — Hunger
- `HungerDecayTests`: `hungerDecaysOneTickPerInterval`
- `HungerDecayTests`: `hungerDecaysMultipleTicksInOneCall`
- `HungerDecayTests`: `hungerNeverGoesNegative`
- `HungerDecayTests`: `hungerDecayCarriesRemainderForward`
- `HungerDecayTests`: `hungerDecayIsPure`
- `HungerDecayTests`: `tickInvokesHungerDecay`
- `CatchUpHungerTests`: `aMonthAwayDoesNotKillTheHungerCounter`

### Part 6 — Remaining rules
- `HappinessDecayTests`: `happinessDecaysOneTickPerInterval`
- `HappinessDecayTests`: `happinessNeverGoesNegative`
- `PoopScheduleTests`: `poopIsScheduledOnFirstTick`
- `PoopScheduleTests`: `poopIsAppliedWhenDue`
- `PoopScheduleTests`: `multipleOverduePoopsBatch`
- `PoopScheduleTests`: `poopSchedulingIsDeterministicForFixedSeed`
- `SleepWindowTests`: `sleepStartsInsideWindow`
- `SleepWindowTests`: `sleepEndsOutsideWindow`
- `SleepWindowTests`: `sleepWindowBoundaryIsHalfOpen`
- `SleepWindowTests`: `nonWrappingWindowAlsoWorks`

### Part 7 — Config
- `CatalogLoaderTests`: `loadsBundledCatalogWithoutThrowing`
- `CatalogLoaderTests`: `defaultsApplyWhenSpeciesOmitsField`
- `CatalogLoaderTests`: `evolutionCandidatesCookCorrectly`
- `CatalogLoaderTests`: `unknownEvolutionKindThrows`

### Part 8 — Evolution
- `EvolutionChooserTests`: `chooserReturnsNilWhenSpeciesHasNoGrowth`
- `EvolutionChooserTests`: `chooserReturnsNilBeforeMinAge`
- `EvolutionChooserTests`: `chooserPicksFromCandidatesAfterMinAge`
- `EvolutionChooserTests`: `chooserIsDeterministicForSameSeed`
- `EvolutionGoldenDistributionTests`: `evolutionDistributionMatchesGolden`

### Part 9 — Store
- `FileStoreTests`: `savesAndLoadsRoundTrip`
- `FileStoreTests`: `loadFromEmptyDirectoryThrowsNotFound`
- `FileStoreTests`: `snapshotsRotate`
- `FileStoreTests`: `atomicWriteSurvivesPartialFailureSimulation`
- `MigrationTests`: `migratesV1SaveToV2`
- `AutosaveTests`: `autosaveCoalesceWritesWithin60s`
- `AutosaveTests`: `autosaveFlushesAfterInterval`

### Part 10 — Testing
- `PropertyTests`: `tickPreservesNeedsBounds` (×200)
- `PropertyTests`: `tickIsDeterministicForFixedInputs` (×200)
- `PropertyTests`: `careMistakesNeverGoNegative` (×200)
- `PropertyTests`: `evolutionNeverProducesUnknownSpecies` (×100)
- `ScenarioTests`: `neglectedPetEndsInPoorShape`
- `ScenarioTests`: `wellCaredForPetMakesItThroughDay`
- `ScenarioTests`: `evolutionFiresAfterMinAgeUnderGoodCare`
- `PoopDistributionGoldenTests`: `poopDelayDistributionIsUniformBetweenBounds`
- `PerformanceTests`: `twentyFourHourCatchUpIsCheap`
- `ImportHygieneTests`: `simCoreDoesNotImportSwiftUI`
- `ImportHygieneTests`: `simStoreDoesNotImportSwiftUI`
- `ImportHygieneTests`: `simLinkDoesNotImportSwiftUI`

### Part 11 — SimUI
- `IntentsTests`: (your additions per exercise)
- `PetSessionTests`: `adapterAppliesFeedIntent`
- `PetSessionTests`: `adapterReloadsExistingSave`

### Part 12 — SimLink
- `BattleLockstepTests`: `sameSharedSeedSameOutcome`
- `BattleLockstepTests`: `differentSharedSeedsDifferentRolls`
- `BattleLockstepTests`: `battleEventuallyEnds`
- `LinkBattleTests`: `twoTransportsAgreeOnBattleOutcome`
- `LinkBattleTests`: `desyncRaisesError`

### Part 13 — iCloud
- `CloudResolutionTests`: `cloudWinsWhenItIsMoreRecent`
- `CloudResolutionTests`: `localWinsWhenItIsMoreRecent`
- `CloudResolutionTests`: `cloudFillsEmptyLocal`
- `CloudResolutionTests`: `bothMissingThrows`
- `SpeciesSeenKVSTests`: `kvsSetIsAppendOnly`

### Part 14 — Shipping
- `ShipSmokeTest`: `endToEndCycleSurvivesRestart`

## Headline numbers

- **Distinct test functions**: ~70.
- **Parametric invocations**: ~700 (the property tests).
- **Total `#expect` calls executed**: well north of 1,000.
- **Approximate wall-clock for `swift test --parallel`**: under 5 seconds on a modern Mac.
- **Lines of Swift in `SimCore`**: roughly 1,200, including types and rules.
- **Lines of Swift in everything else**: roughly 1,500.
- **`import SwiftUI` count in `SimCore` / `SimStore` / `SimLink`**: zero, enforced by the hygiene test.
- **`Date()` calls inside any `Sources/SimCore/Rules/` file**: zero, enforced by the rule signatures themselves.

## The series, in one sentence each

1. **Skeleton**: four targets, dependency direction in the manifest, smoke tests.
2. **Foundations**: the value-typed tree, `Mode` as an enum, every date on the save.
3. **PRNG**: `SplitMix64`, in the save, no system random in `SimCore`.
4. **Tick**: `now` is an argument, 24-hour catch-up clamp, backwards-clock anomaly.
5. **Hunger**: the first pure rule and the six-shape test pattern.
6. **Needs**: happiness, poop scheduling with RNG, sleep windows with `Calendar`.
7. **Config**: YAML in, `SpeciesCatalog` out, rules read from species.
8. **Evolution**: weighted sampling, modifiers, golden distribution test.
9. **Store**: `SaveGame`, `schemaVersion`, autosave + 60s backstop, migrations.
10. **Testing**: unit, property, scenario, golden, the one performance budget.
11. **SimUI**: the `@Observable` adapter, the `.task` tick pump, leaf views.
12. **SimLink**: lockstep battle, MultipeerConnectivity, FNV-1a desync check.
13. **iCloud**: CloudKit for the save, KVS for sets, most-recent-tick wins.
14. **Shipping**: app group, crash simulator, MetricKit, TestFlight checklist.

The pet keeps growing.
