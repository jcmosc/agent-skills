# Access Control and Modules

Access levels and module boundaries are how the codebase states what clients may depend on. Grant the least access that works, and keep lower-level modules unaware of the modules built on them.

## Grant the minimum access

Question every `public` declaration. Keep implementation types internal unless a client needs them. Make helpers `private` or `fileprivate`. This includes the underscored modifier that several public modifiers share, such as `_contribute(_:)`, which belongs in the same file as them. If another file needs the helper, that usually means its concept is missing a proper API. Remove `package` and `public` modifiers that nothing outside the scope uses.

Keep a public accessor and its private implementing type adjacent, with the implementation as a private nested type. A file that declares several accessors interleaves them, each followed by its own implementation, rather than listing every accessor before every implementation. Hold every file of the same kind to this, so that no family of files follows a pattern of its own.

```swift
extension Palette {
    public static var accent: Palette { Palette(AccentSource()) }

    private struct AccentSource: PaletteSource {
        func resolve(in environment: EnvironmentValues) -> Color.Resolved { ... }
    }
}
```

## Design each SPI group as a domain

An `@_spi` group is an interface for one kind of client, such as code that builds its own domain on the module. Design it as you would any other bounded context: a small, coherent set of concepts in that client's terms, with its own types, invariants and documentation, which the module can keep stable while its internals change. A group is not a way to reach internals that a client happens to need. Marking an internal property `@_spi` exposes the implementation and ties every client to it.

When a client needs something the group lacks, find the concept it's missing and add that, in the group's terms. If the client only needs to read or replace an implementation detail, rethink the design on one side or the other instead of exposing the detail.

Remove catch-all groups such as `@_spi(Internal)`, which are collections of internals by construction, and groups that a new one makes obsolete. Where small, public, domain-agnostic primitives serve the client, prefer those to SPI.

```swift
// AVOID: The group exposes the module's layout state so that a client can get around access control.
extension RenderInputs {
    @_spi(Extensions) public var clipRect: Attribute<Rect> { get set }
    @_spi(Extensions) public var transform: Attribute<Transform> { get set }
}
```

```swift
// PREFER: The group offers concepts of its own, in its clients' terms, and the layout state stays internal.
@_spi(Embedding)
public struct EmbeddedInputs {
    public init(_ inputs: RenderInputs)
    public var environment: Attribute<EnvironmentValues> { get set }
    public subscript<Key: EmbeddedInput>(key: Key.Type) -> Key.Value { get set }
}
```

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
