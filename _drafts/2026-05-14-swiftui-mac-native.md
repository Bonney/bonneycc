---
title: Building a Mac-Assed App in SwiftUI Without Apologizing for the Framework
date: 2026-05-14
---

SwiftUI has spent six years being the framework that *almost* works on the Mac. The pattern, repeated across countless blog posts and conference talks, goes like this: you start a new project, declare a `WindowGroup`, drop in a `NavigationSplitView`, and within an hour you have something that runs on macOS. Within a day you notice the toolbar items collapse strangely. Within a week you've learned that `.sheet` looks wrong, that the sidebar collapses to a hamburger when you don't want it to, that `TextField` doesn't accept the Emacs bindings every other Mac text view supports, and that your "native" app feels like an iPad app that wandered onto the wrong operating system.

I've shipped Mac apps with AppKit. I'm now building one in SwiftUI — a small virtual-pet companion that lives in the menu bar and opens a proper window when you click it. After enough months of frustration and enough experiments to know which workarounds compound and which don't, I've landed on a working philosophy: **SwiftUI is the right choice for new Mac apps in 2026, but only if you treat it as a layout and binding engine bolted on top of AppKit, not as a replacement for it.**

This post is the version of that lesson I wish someone had given me at the start.

## The "Mac-assed" bar is higher than you think

Brent Simmons coined "Mac-assed Mac app" to describe software that doesn't just *run* on macOS but feels like it was *made* for it: keyboard navigation that works, contextual menus everywhere, drag-and-drop into and out of every reasonable surface, proper window restoration, services menu integration, Dock menus, undo stacks, AppleScript hooks for power users. None of those are flashy. All of them are load-bearing for the experience of a Mac user who has been training their muscle memory since System 7.

SwiftUI ships almost none of this out of the box. What it does ship is the layout engine, the data-flow model, and the declarative view tree. Treat those as the win they are, and reach for AppKit interop whenever the platform expects something SwiftUI doesn't offer. The good news: AppKit interop in 2026 is *much* better than it was in 2020. `NSViewRepresentable` is stable. `NSHostingController` and `NSHostingView` go both directions. You can mix and match a single screen without anyone noticing.

## Architecture: SwiftUI inside, AppKit at the edges

The mental model I've settled on: **SwiftUI is your living room, AppKit is your house frame.** The user lives in the SwiftUI views. The window chrome, the menu bar, the dock interactions, and the inter-window behaviors live in AppKit, because that's where the OS actually expects to find them.

Concretely, that means:

- The app delegate is an `NSApplicationDelegate`, not just a `@main` `App` struct. You will need it for `applicationShouldHandleReopen(_:hasVisibleWindows:)`, dock menus, services, and a hundred other hooks that the SwiftUI `App` protocol still doesn't surface.
- Your windows are created by `NSWindow` (or by SwiftUI's `Window` / `WindowGroup`, with an `NSWindowDelegate` attached via `.onAppear` to grab a reference). Either way, you need a handle to the actual window object so you can control restoration, fullscreen, tabbing, and titlebar customization.
- The menu bar is built with `.commands { }` for the easy 80%, and an `NSMenu` for the parts SwiftUI's `CommandMenu` still can't express — dynamic submenus driven by document state, recently-opened lists with custom icons, services routing.

A useful rule of thumb: if Apple's first-party apps do something on macOS and your SwiftUI sketch doesn't, the gap is almost never "Apple has secret APIs." It's that SwiftUI hasn't exposed the AppKit one yet. Drop down a level.

## The five things SwiftUI gets wrong on macOS, and what to do about them

### 1. Sheets that look like they escaped from iOS

`.sheet(isPresented:)` on macOS produces a small floating modal that animates from the top of the parent window. On iOS that's correct. On Mac it's a regression — most Mac sheets should either be document-modal *attached* sheets (sliding from the titlebar) or proper independent windows, depending on whether they're tied to one document.

Two workarounds, in order of complexity:

```swift
// 1. For settings-style ephemeral UI, use a Window scene instead.
Window("Preferences", id: "preferences") {
    PreferencesView()
}
.windowResizability(.contentSize)
```

```swift
// 2. For genuinely modal flows, present via NSWindow.beginSheet from a
// NSViewRepresentable bridge so you get the real attached-sheet animation.
```

The second pattern is more code, but it's a 60-line one-time helper and your users will never again wonder why your "modal" floats six inches above the document it claims to be modal to.

### 2. `NavigationSplitView` collapsing in ways nobody asked for

`NavigationSplitView` is the right primitive — it gives you a real `NSSplitViewController` underneath. But its default behavior of automatically collapsing the sidebar at narrow widths is iOS-brained. Mac users size windows deliberately. If they want the sidebar gone, they'll hit `⌃⌘S`.

```swift
NavigationSplitView(columnVisibility: $columnVisibility) {
    Sidebar()
} detail: {
    DetailView()
}
.navigationSplitViewStyle(.balanced)
```

Bind `columnVisibility` explicitly, wire it to a `@SceneStorage` value so it persists per-window, and add a toolbar button (`ToolbarItem(placement: .navigation)`) that toggles it. Now the user is in control.

### 3. Toolbars that re-flow at the wrong moments

Toolbar items in SwiftUI on macOS have a leading/trailing/principal model borrowed from iOS, and a separate `customizationBehavior` that *almost* works. The trap: items collapse into an overflow menu based on the window width *as SwiftUI sees it*, which sometimes lags or miscounts when you have variable-width items.

The fix is unromantic: give every `ToolbarItem` a stable `id`, use `.customizationBehavior(.disabled)` for items that must always be visible, and reach for `NSToolbar` via `NSToolbarDelegate` for any toolbar that needs more than ten items, dynamic content, or a real customization palette. SwiftUI toolbars are great for ten-item Single Window Utilities. Beyond that, AppKit pays for itself in an afternoon.

### 4. The text-editing experience

`TextField` and `TextEditor` in SwiftUI on macOS still don't fully respect the system-wide Emacs key bindings that every other Mac text view supports out of the box. They don't handle ligatures the way `NSTextView` does. They don't expose the rich attributed-text APIs that an actual writing app needs.

For any text surface bigger than a search field, wrap an `NSTextView`:

```swift
struct RichTextEditor: NSViewRepresentable {
    @Binding var text: NSAttributedString

    func makeNSView(context: Context) -> NSScrollView {
        let scrollView = NSTextView.scrollableTextView()
        let textView = scrollView.documentView as! NSTextView
        textView.isRichText = true
        textView.allowsUndo = true
        textView.delegate = context.coordinator
        return scrollView
    }

    func updateNSView(_ scrollView: NSScrollView, context: Context) {
        guard let textView = scrollView.documentView as? NSTextView,
              textView.attributedString() != text else { return }
        textView.textStorage?.setAttributedString(text)
    }

    func makeCoordinator() -> Coordinator { Coordinator(self) }

    final class Coordinator: NSObject, NSTextViewDelegate {
        var parent: RichTextEditor
        init(_ parent: RichTextEditor) { self.parent = parent }

        func textDidChange(_ notification: Notification) {
            guard let textView = notification.object as? NSTextView else { return }
            parent.text = textView.attributedString()
        }
    }
}
```

Sixty lines and your users get the editor they actually expect. The version that's pure SwiftUI will frustrate the people who care most about your app.

### 5. Window restoration that doesn't restore anything

SwiftUI's `@SceneStorage` works, but it works *only* for the properties you remember to store. It doesn't restore window position, doesn't restore selection across a multi-pane layout unless you wire each pane individually, and doesn't restore deep navigation paths unless you reconstruct them by hand.

The pragmatic answer: lean on AppKit's `NSWindow.isRestorable` and provide an `NSWindowRestoration` class. The boilerplate is ugly but it's once-per-app, and you get the same restoration behavior as Pages or Xcode for free. Don't try to reinvent this in SwiftUI; it isn't a job the framework wants yet.

## The perf trap nobody warns you about: closures in the Environment

The single biggest performance regression I've shipped in SwiftUI was passing a closure through the `Environment`. The setup looked harmless:

```swift
struct OnSelectKey: EnvironmentKey {
    static let defaultValue: (Pet) -> Void = { _ in }
}

extension EnvironmentValues {
    var onSelectPet: (Pet) -> Void {
        get { self[OnSelectKey.self] }
        set { self[OnSelectKey.self] = newValue }
    }
}
```

Then somewhere up the tree:

```swift
PetListView()
    .environment(\.onSelectPet) { pet in
        store.select(pet)
    }
```

The trap: closures are not `Equatable`. SwiftUI's diffing falls back to "the environment changed, re-evaluate every descendant." On a list with a few hundred rows, each scroll tick re-ran the body of every visible cell. CPU pinned at 80% on an M2 just animating a scroll.

The fix is either (a) wrap the closure in a value type that conforms to `Equatable` by comparing the identity of the owning object, or (b) put the action on an `@Observable` model passed via `@Environment` instead of as a bare closure. The second is what I'd recommend now that `@Observable` is the default:

```swift
@Observable
final class PetCoordinator {
    func select(_ pet: Pet) { /* ... */ }
}

// Inject once at the root.
ContentView()
    .environment(coordinator)

// Use it directly in the leaf.
struct PetRow: View {
    @Environment(PetCoordinator.self) private var coordinator
    let pet: Pet

    var body: some View {
        Button(pet.name) { coordinator.select(pet) }
    }
}
```

`@Observable` tracks which properties a given view actually reads. The leaf row depends on `pet.name` (a value passed in) and the *existence* of the coordinator, not any of its mutable state — so scrolling no longer thrashes. Verify it with Instruments' SwiftUI template; you'll see the per-frame body-invocation count drop by an order of magnitude.

## Menu-bar apps: SwiftUI's actual sweet spot on the Mac

There's an irony in all of this. The place where SwiftUI on macOS is *unambiguously* better than AppKit is the place AppKit was most awkward: menu-bar apps.

```swift
@main
struct PetApp: App {
    var body: some Scene {
        MenuBarExtra("Pet", systemImage: "pawprint.fill") {
            PetMenuContent()
        }
        .menuBarExtraStyle(.window)
    }
}
```

`MenuBarExtra` with `.window` style gives you a real popover-style panel hanging off the menu bar, fully SwiftUI inside, with the system handling all the focus and dismissal behavior. The AppKit version of this required `NSStatusItem`, an `NSPopover`, an event monitor for outside clicks, and at least one weekend.

If you're building anything menu-bar-shaped — a timer, a clipboard manager, a status monitor, a virtual pet that occasionally judges you — start in SwiftUI and don't look back. This is the corner of the framework that earned its name.

## A short, opinionated starter checklist

For a new Mac app in 2026, here's the order I'd build things in:

1. **Project skeleton with both an `App` and an `NSApplicationDelegate`.** Wire the delegate via `@NSApplicationDelegateAdaptor`. You'll need it eventually; have it ready now.
2. **State via `@Observable`, not `ObservableObject`.** Closures-in-Environment is a footgun; pass models instead.
3. **One real window built with `WindowGroup` *or* `Window`, plus an `NSWindowDelegate` you can hold a reference to.** Customize chrome via `.windowStyle`, `.windowToolbarStyle`, and direct `NSWindow` property tweaks where SwiftUI hasn't exposed the knob yet.
4. **Menu bar via `.commands { }`** for File / Edit / View, augmented with an `NSMenu`-backed app menu when you need dynamic items.
5. **Settings via `Settings { }`** if your prefs are simple, or a dedicated `Window(id:)` scene if you have tabs and need real layout.
6. **Any text surface bigger than a search field: wrap `NSTextView`.** Don't fight `TextEditor`.
7. **Restoration: `NSWindow.isRestorable = true` and an `NSWindowRestoration` class.** Don't try to do this in `@SceneStorage` alone.
8. **A `MenuBarExtra` if your app has any ambient/notification surface at all.** It's nearly free and Mac users love them.

## The takeaway

SwiftUI on the Mac in 2026 is good enough to bet a new app on. It is *not* good enough to bet without knowing where the seams are. The frustration most developers feel after a few weeks is real, but it's almost always traceable to one of two mistakes: treating macOS as "iPad with a mouse," or treating SwiftUI as a complete UI framework rather than a layout layer with excellent AppKit interop.

Build SwiftUI-first, fall to AppKit early and without guilt, and your app will feel like the platform — keyboard-driven, restoration-aware, drag-and-drop everywhere, the kind of software a long-time Mac user notices not because it's flashy but because nothing about it is wrong.

That's the bar. SwiftUI can clear it. It just won't do it for you.
