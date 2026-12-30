# Formatting and Packages

Formatting follows the conventions used by Apple and swiftlang repositories. When something isn't covered here, do what those repositories do.

## Layout

- Keep lines to 120 columns.
- Don't indent the bodies of `#if` blocks.
- Keep signatures, argument lists, and clauses on one line when they fit.
- Wrap long comments by hand, because swift-format doesn't.
- Don't leave a blank line between an attribute and the declaration it annotates.

```swift
// AVOID
@ViewBuilder

var header: some View { ... }
```

```swift
// PREFER
@ViewBuilder
var header: some View { ... }
```

## Small idioms

- Use `append(contentsOf:)` to append a sequence, not `+=`, so that code building one collection uses the append methods throughout.
- Use the `anyAppleOS` form of `@available` when every Apple platform shares the same version.

```swift
@available(anyAppleOS 27, *)
public struct Gauge { ... }
```

## Package.swift

- Set `swift-tools-version` to the minimum version that supports the features the package uses.
- Keep dependency lists sorted alphabetically within their groups.
- List a module's unit-test target before its other test targets, such as end-to-end tests, and keep the targets of each module together.
- Remove comments that don't carry information.
