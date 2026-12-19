---
title: "Part 1 — Project skeleton"
date: 2026-05-17
series: deterministic-sim-core
part: 1
---

**Goal.** By the end of this part, you will have an empty SwiftPM workspace with four library targets — `SimCore`, `SimLink`, `SimStore`, `SimUI` — wired so each one can only see the layers below it, plus a passing placeholder test in each.

## Prerequisites

- Xcode 16.2+, Swift 6.0+, macOS 15+ (or Linux for parts 1–10).
- A terminal. No prior code.

## Concepts

1. **Dependency direction is structural, not a guideline.** If `SimCore` is allowed to `import SimUI`, sooner or later it will. The package manifest is what makes that physically impossible.
2. **One package, many targets** is cheaper than four packages. Tests, builds, and CI all stay in one place.
3. **Tests start in part 1.** Every target gets a smoke test from the moment it exists, so the first time a real rule lands it's running inside a known-good harness.

## Step-by-step build

### 1. Create the package

```sh
mkdir VirtualPet && cd VirtualPet
swift package init --type library --name VirtualPet
rm -rf Sources Tests
mkdir -p Sources/SimCore Sources/SimLink Sources/SimStore Sources/SimUI
mkdir -p Tests/SimCoreTests Tests/SimLinkTests Tests/SimStoreTests Tests/SimUITests
```

Wiping the generated `Sources/` and `Tests/` is intentional — the auto-generated layout has one target, and we want four.

### 2. Write the package manifest

Create `Package.swift`:

```swift
// swift-tools-version:6.0
import PackageDescription

let package = Package(
    name: "VirtualPet",
    platforms: [.iOS(.v18), .macOS(.v15)],
    products: [
        .library(name: "SimCore",  targets: ["SimCore"]),
        .library(name: "SimLink",  targets: ["SimLink"]),
        .library(name: "SimStore", targets: ["SimStore"]),
        .library(name: "SimUI",    targets: ["SimUI"]),
    ],
    dependencies: [],
    targets: [
        .target(name: "SimCore",  dependencies: []),
        .target(name: "SimLink",  dependencies: ["SimCore"]),
        .target(name: "SimStore", dependencies: ["SimCore"]),
        .target(name: "SimUI",    dependencies: ["SimCore", "SimLink", "SimStore"]),

        .testTarget(name: "SimCoreTests",  dependencies: ["SimCore"]),
        .testTarget(name: "SimLinkTests",  dependencies: ["SimLink"]),
        .testTarget(name: "SimStoreTests", dependencies: ["SimStore"]),
        .testTarget(name: "SimUITests",    dependencies: ["SimUI"]),
    ]
)
```

The dependency list is the architectural commitment. `SimCore` depends on nothing. `SimLink` and `SimStore` depend on `SimCore` and nothing else. Only `SimUI` knows about more than one sibling. Try to add `dependencies: ["SimUI"]` to `SimCore` later and SwiftPM will refuse.

### 3. Place a sentinel file in each target

Each target needs at least one source file to compile. We'll use them as version-namespace anchors.

`Sources/SimCore/SimCore.swift`:

```swift
public enum SimCore {
    public static let version = "0.1.0"
}
```

`Sources/SimLink/SimLink.swift`:

```swift
public enum SimLink {
    public static let version = "0.1.0"
}
```

`Sources/SimStore/SimStore.swift`:

```swift
public enum SimStore {
    public static let version = "0.1.0"
}
```

`Sources/SimUI/SimUI.swift`:

```swift
public enum SimUI {
    public static let version = "0.1.0"
}
```

`public enum` with only static members is the Swift idiom for "namespace, not instantiable." Easier to grep than four `Foo.swift` files containing nothing.

### 4. Place a smoke test in each test target

`Tests/SimCoreTests/SimCoreSmokeTests.swift`:

```swift
import Testing
@testable import SimCore

@Test func simCoreVersionIsSet() {
    #expect(SimCore.version == "0.1.0")
}
```

Same shape in the other three, swapping the module name:

`Tests/SimLinkTests/SimLinkSmokeTests.swift`:

```swift
import Testing
@testable import SimLink

@Test func simLinkVersionIsSet() {
    #expect(SimLink.version == "0.1.0")
}
```

`Tests/SimStoreTests/SimStoreSmokeTests.swift`:

```swift
import Testing
@testable import SimStore

@Test func simStoreVersionIsSet() {
    #expect(SimStore.version == "0.1.0")
}
```

`Tests/SimUITests/SimUISmokeTests.swift`:

```swift
import Testing
@testable import SimUI

@Test func simUIVersionIsSet() {
    #expect(SimUI.version == "0.1.0")
}
```

`swift-testing` (`import Testing`, `@Test`, `#expect`) is the framework the essay uses. It ships with the Swift 6 toolchain — no extra dependency.

### 5. Directory tree at the end of this part

```
VirtualPet/
├── Package.swift
├── Sources/
│   ├── SimCore/SimCore.swift
│   ├── SimLink/SimLink.swift
│   ├── SimStore/SimStore.swift
│   └── SimUI/SimUI.swift
└── Tests/
    ├── SimCoreTests/SimCoreSmokeTests.swift
    ├── SimLinkTests/SimLinkSmokeTests.swift
    ├── SimStoreTests/SimStoreSmokeTests.swift
    └── SimUITests/SimUISmokeTests.swift
```

## Checkpoint

```sh
swift test
```

Expected (modulo ordering):

```
◇ Test simCoreVersionIsSet() started.
✔ Test simCoreVersionIsSet() passed
◇ Test simLinkVersionIsSet() started.
✔ Test simLinkVersionIsSet() passed
◇ Test simStoreVersionIsSet() started.
✔ Test simStoreVersionIsSet() passed
◇ Test simUIVersionIsSet() started.
✔ Test simUIVersionIsSet() passed
✔ Test run with 4 tests passed
```

Also verify the architectural commitment by trying to violate it: edit `Sources/SimCore/SimCore.swift` to add `import SimUI`. `swift build` will fail with "no such module 'SimUI'." Revert it.

## Exercises

1. Add a `git init` and a `.gitignore` covering `.build/`, `.swiftpm/`, `*.xcodeproj`, and `.DS_Store`. Commit the skeleton.
2. Add a `Makefile` (or `justfile`) with `test`, `build`, and `clean` targets that wrap the SwiftPM commands. You'll appreciate it by part 10.
3. Add `swift-format` configuration at the repo root (`.swift-format`) and run it as part of the test target's CI script. This series doesn't enforce a style, but consistent formatting makes the per-part diffs in later articles readable.

## What's next

Part 2 fills `SimCore` with the value-typed state tree the rest of the series mutates: `PetState`, `Needs`, `Stats`, `Mode`, `Species`, `History`, `Flags`. No rules yet — just the shape of the world. By the end of part 2, `let snapshot = state` will be your time-travel debugger.
