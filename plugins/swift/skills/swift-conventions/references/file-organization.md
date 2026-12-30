# File and Code Organization

A reader should be able to find a type from its name, and understand a folder from its contents. Organize by concept, and keep each file focused on one type.

## One type per file

Put each type in its own file, named after the type. Keep a type and its companion types, such as `Gauge` and `Gauge.Resolved`, in the same file rather than splitting them across paired files.

Name a file of extensions after what they add, so that its name doesn't suggest they extend something else. Modifiers named `highlighted(by:)` that take a `Marker` go in `HighlightedModifiers.swift`, because `MarkerModifiers.swift` sounds like modifiers on markers.

Put an extension that connects two types in the file of the one that depends on the other. An initializer that makes a general `Label` from a `Contact` goes in `Contact.swift`, so that `Label.swift` can be read without knowing that contacts exist.

Put an extension that only one file uses in that file, and make it `fileprivate`, even if it extends a core type that has its own file. How an `OrderExporter` finds the line items of an `Order` is part of exporting, so it doesn't belong in `Order.swift`. Move it to the type's file once other files need it and it says something about the type in its own right.

When adding a type to a family, follow the existing members exactly: the file name pattern, the namespace extension, and the documentation coverage.

## Folders mirror the domain

Place files in concept-named folders that mirror the domain model, and add subfolders when a folder holds a cohesive cluster of related types. Keep sibling concepts at the same nesting level. Within that structure:

- Separate general protocols from their concrete conformers, for example by putting the conformers in a subfolder.
- Keep configuration and environment types apart from the value types they parameterize.
- Keep primitive values apart from semantic values.
- Don't put core types and domain-specific conformances side by side as siblings.

Name a folder after what it contains, and rename it when its contents change role.

## Namespaces contain only their conformers

A caseless `enum` used as a namespace for a protocol's concrete types contains only types that conform to that protocol. Helper and currency types go outside it.

```swift
public protocol Transition { ... }

public enum Transitions {
    public struct Fade: Transition { ... }
    public struct Slide: Transition { ... }
}

// Not a Transition, so it lives outside the namespace.
public struct TransitionTiming { ... }
```

Apply a structural pattern like this to every peer group, or to none of them.

## Declare conformances in extensions

Declare conformances, especially `Sendable` and `@unchecked Sendable`, in separate extensions rather than in the primary declaration.

```swift
// AVOID
final class ImageCache: @unchecked Sendable { ... }
```

```swift
// PREFER
final class ImageCache { ... }

extension ImageCache: @unchecked Sendable {}
```

## Order declarations consistently

- Put the primary requirement first and derived members after it, in the same order in every conformer.
- Keep related methods and overloads adjacent.
- Keep a method next to the type that implements it, such as a modifier's extension method and its modifier struct. When a file holds several such pairs, finish one before starting the next, even if that repeats an extension, so that each feature reads in one place. Don't group declarations by kind, with all the extension methods at the top and all the structs at the bottom. Methods that share one type sit together beside it.
- Keep property and parameter order consistent across related declarations.
- Order the parts of a file the same way in every file of the same kind, so that a reader knows where to look. Before writing a new file, check how the files beside it order their declarations. A file that declares a modifier puts the extension method that applies it first, before the modifier type, so that it opens with what callers use. Follow the order that most of the existing files use, and don't reorder files that the change doesn't otherwise touch.
- Group conceptually related conditions together within an expression.

## Inline trivial helpers

Inline one-line helpers and single-use test helpers. Prefer a `switch` expression at the point of use to a small one-off function. Remove methods that only forward to another method.

```swift
// AVOID
private func symbolName(for state: ToggleState) -> String {
    switch state {
    case .on: "checkmark"
    case .off: "xmark"
    }
}

let image = Image(systemName: symbolName(for: state))
```

```swift
// PREFER
let image = Image(systemName: switch state {
    case .on: "checkmark"
    case .off: "xmark"
})
```

## Don't add indirection that changes nothing

Moving a hard-coded assumption into a named constant doesn't remove the assumption. Fix it at the root.

```swift
// AVOID: Still assumes a 4-point grid; the assumption just has a name now.
static let gridUnit = 4.0

func snapped(_ value: Double) -> Double {
    (value / Self.gridUnit).rounded() * Self.gridUnit
}
```

```swift
// PREFER: Read the configured unit, so any grid works.
func snapped(_ value: Double, in environment: EnvironmentValues) -> Double {
    let unit = environment.gridUnit
    return (value / unit).rounded() * unit
}
```

Don't keep an old type alongside the new one that supersedes it.

## Reuse before writing

Before writing a helper, look for one that already exists: a static factory on the type, an existing provider, the standard library, or swift-algorithms. Once a shared helper lands, use it rather than keeping hand-built copies.

```swift
// AVOID
var rows: [[Cell]] = []
for start in stride(from: 0, to: cells.count, by: columns) {
    rows.append(Array(cells[start..<min(start + columns, cells.count)]))
}
```

```swift
// PREFER
import Algorithms

let rows = cells.chunks(ofCount: columns)
```

## Use the framework's idioms

Where content is composed, use the codebase's result builder rather than ad-hoc parameter types. Express wrapping behavior as a modifier when that is the framework's idiom. Generate output with the codebase's structured file and code model, not with string concatenation. Keep ad hoc string builders in the test target until a proper construct exists.
