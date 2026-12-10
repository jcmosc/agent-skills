# Access Control and Modules

Access levels and module boundaries are how the codebase states what clients may depend on. Grant the least access that works, and keep lower-level modules unaware of the modules built on them.

## Grant the minimum access

Question every `public` declaration. Keep implementation types internal unless a client needs them. Make helpers `private` or `fileprivate`. Remove `package` and `public` modifiers that nothing outside the scope uses.

Keep a public accessor and its private implementing type adjacent, with the implementation as a private nested type.

```swift
extension Palette {
    public static var accent: Palette { Palette(AccentSource()) }

    private struct AccentSource: PaletteSource {
        func resolve(in environment: EnvironmentValues) -> Color.Resolved { ... }
    }
}
```

## Use one deliberate SPI group

Expose APIs meant for extension authors through a single, deliberately named `@_spi` group rather than making them `public`. Remove catch-all groups such as `@_spi(Internal)`, and remove groups that a new one makes obsolete.

Where cross-module extension can be served by small, public, domain-agnostic primitives, prefer those to adding SPI attributes.

## Respect dependency direction

Lower-level modules stay domain-agnostic and never mention the higher-level modules or clients built on them. Logic specific to one backend lives in that backend's module. Shared vocabulary and currency types live in the lower module, so higher modules can share them without depending on each other.

```swift
// AVOID: The core module refers to one of its clients.
// Core/Layout.swift
func layout(_ node: Node, for renderer: StylesheetRenderer)
```

```swift
// PREFER: The core exposes a domain-agnostic primitive, and the client
// adapts it.
// Core/Layout.swift
func layout(_ node: Node, in context: LayoutContext)
```

## Add modules only when needed

Don't add a module or target until it's needed. Prefer the existing module structure plus `#if` to a new module when only part of a module is needed.

When a user-facing module is built on a core module, re-export the core so clients import a single module, and don't ship the core as a separate product.

```swift
// Sources/Toolkit/Exports.swift
@_exported import ToolkitCore
```

## Keep standard implementations self-contained

A module that implements an external standard contains only that standard, and owns every type it depends on, so it could become its own package. Project-specific logic built on the standard goes elsewhere.
