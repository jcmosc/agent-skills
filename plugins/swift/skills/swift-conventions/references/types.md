# Types and Data Modeling

Choose representations that let the compiler check what a value can be. A string or a raw number that could hold anything moves errors from compile time to run time and makes the code harder to read.

## Closed sets are enums; open sets are data

- If the system fixes the set of values, use a closed `enum`.
- If users can extend the set, model it as data, such as a string-backed name or a dictionary keyed by name, not as an enum.
- If there is a known set plus free-form values, use an enum with a case for each known value and a `custom(String)` case.

```swift
// AVOID
func setFontFamily(_ family: String)
```

```swift
// PREFER
enum FontFamily: Hashable {
    case serif
    case sansSerif
    case monospace
    case custom(String)
}
```

Keep an enum exhaustive over its category. If a change means it no longer covers every member, rework the API until it does.

## Give distinct forms distinct cases

Give each distinct form of a value its own case rather than one catch-all case. Conversely, collapse a singular case into its list case when the singular is just a list of one.

```swift
// AVOID: `single` is just `list` with one element.
enum FallbackFonts {
    case single(String)
    case list([String])
}
```

```swift
// PREFER
enum FallbackFonts {
    case names([String])
}
```

Store data that only some forms have in the associated values of their cases, not in a second property beside the enum. Two properties that have to agree allow combinations that mean nothing.

```swift
// AVOID: A circle can have a corner radius, and a rectangle can lack one.
struct Outline {
    var shape: Shape
    var cornerRadius: Double?
}
```

```swift
// PREFER
enum Outline {
    case circle
    case rectangle(cornerRadius: Double)
}
```

A computed property on an enum has to mean something for every case. If it only applies to some of them, give those cases an enum of their own and declare it there, even if its cases overlap with the larger enum's. A `default` branch that returns a placeholder is the sign: it gives an answer where the question makes no sense, and the compiler stops pointing out new cases that need a real one. An enum that looks like a duplicate is worth keeping for this reason alone.

```swift
// AVOID: A comment has no precedence, and a new operator silently gets this one.
extension Token {
    var precedence: Precedence {
        switch self {
        case .plus: .additive
        case .times: .multiplicative
        default: .lowest
        }
    }
}
```

```swift
// PREFER: Only operators have a precedence, and each one has to state it.
extension Operator {
    var precedence: Precedence {
        switch self {
        case .plus: .additive
        case .times: .multiplicative
        }
    }
}
```

When modeling a value defined by a specification, cover every form the specification supports, not only the one you need right now. Name cases after the specification's grammar, and prefer flat associated values to nested cases.

## Use domain value types, not primitives

Use the domain's existing value types instead of `Double` or `String`, so units, formatting, and descriptions are reused rather than reimplemented.

```swift
// AVOID
struct Shadow {
    var x: Double
    var y: Double
    var blur: Double
    var color: String
}
```

```swift
// PREFER
struct Shadow {
    var x: Length
    var y: Length
    var blur: Length
    var color: Color
}
```

Label every argument of a multi-component initializer, and name the labels after the components, not after the encoding (`lightness:chroma:hue:`, not `lch:`).

## Model structure as typed fields

Don't pre-serialize structured data into a string. Store each part as its own typed field.

```swift
// AVOID
let key = "button.background.hover"
```

```swift
// PREFER
struct StyleKey: Hashable {
    var component: Component
    var part: Part
    var state: InteractionState
}
```

For polymorphic data, use an explicit discriminator, such as an enum case, so consumers never have to inspect a value's shape to work out its kind.

## Encode structural distinctions in types

If one element is treated differently from the rest, say so in the type instead of special-casing an index in the logic. Use `Collection.Index` rather than ad-hoc position types. Consider `InlineArray` or a small wrapper to make length invariants between parallel arrays visible.

```swift
// AVOID: Every reader has to know that the first element is the default.
struct Cascade<Value> {
    var values: [Value]
}
```

```swift
// PREFER
struct Cascade<Value> {
    var base: Value
    var overrides: [Override]
}
```

Where it simplifies the model, treat "unset" as an ordinary case rather than maintaining a parallel concept alongside it.

## Use Optional, not sentinel cases

Model "no value" with `Optional`. Don't add sentinel cases such as `unspecified` or `none` to every conforming type. See `environment.md` for environment defaults.

## Nest types where they belong

Nest a type under the type that defines its meaning (`Map.Layer.Name`, not a top-level `MapLayerName`). Nest family-specific companion types, such as a resolved form, inside each owning type rather than sharing one top-level type across families.

This includes private helpers: a type that only serves one other type belongs inside it, even when both are private to the same file. Nesting shows that the helper has no meaning of its own. Drop the words that the outer type already supplies, and prefer an established name for the helper's role, such as `Element` for what a collection holds.

```swift
// AVOID: `RouteStop` only exists for `RouteStops`, and repeats its name.
private struct RouteStop { ... }

private struct RouteStops {
    var elements: [RouteStop]
}
```

```swift
// PREFER
private struct RouteStops {
    struct Element { ... }

    var elements: [Element]
}
```

Keep a type at the top level if several types use it in their own right, or if nesting would make it generic over parameters it doesn't need.

For alternative internal representations of a public type, use a private or internal enum named `Storage`.

```swift
public struct Gradient {
    enum Storage {
        case stops([Stop])
        case preset(Preset)
    }

    let storage: Storage
}
```

Prefer dictionaries keyed by name over arrays when data will be merged or overridden.

## Don't store what can be derived

Compute derivable values on demand. Don't cache a value that is cheap to compute, or one derivable from an index or position, unless there is a measured need. Don't store closures that are set the same way by every initializer; use a method instead. Don't add a per-instance property for a value that is the same for every instance; use a static constant.

```swift
// AVOID: `offset` is always `index * stride` and can drift out of sync.
struct Cursor {
    var index: Int
    var offset: Int
}
```

```swift
// PREFER
struct Cursor {
    var index: Int
    var offset: Int { index * Self.stride }
}
```

Don't keep a second typed reference to an object you already hold. Cast it at the point of use instead (`if let source = base as? any NamedFontSource`).

## Mutate copies of value types

To change one property of a value, copy it into a `var` and mutate it rather than reconstructing the whole value.

```swift
// AVOID
let style = Style(fill: base.fill, stroke: newStroke, opacity: base.opacity)
```

```swift
// PREFER
var style = base
style.stroke = newStroke
```

## Write `any` for existentials

Enable the `ExistentialAny` upcoming feature and write `any` on every existential type.

```swift
// Package.swift
swiftSettings: [.enableUpcomingFeature("ExistentialAny")]

// Source
var renderer: any Renderer
```
