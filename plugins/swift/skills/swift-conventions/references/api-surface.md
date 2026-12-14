# API Surface

Every member of an API is a commitment: it has to be documented, kept consistent with its siblings, and supported. Keep the surface as small as the real use cases allow, and give each concept exactly one way to be expressed.

## Don't add API until it's needed

Don't add parameters, options, override levels, protocols, or convenience initializers for needs that don't exist yet. Remove options that nothing uses, even if a library you are modeling has them.

```swift
// AVOID: Three levels of override for a value that has one real
// customization point.
extension EnvironmentValues {
    @Entry var defaultControlMetrics: any ControlMetrics = StandardControlMetrics()
    @Entry var controlMetrics: (any ControlMetrics)? = nil
    @Entry var buttonMetrics: (any ControlMetrics)? = nil
}
```

```swift
// PREFER: One override that falls back to the default when unset.
extension EnvironmentValues {
    @Entry var controlMetrics: (any ControlMetrics)? = nil
}
```

## Don't expose fixed decisions as parameters

Parameters are for things callers actually vary. If a value is a design decision that has only one sensible setting, keep it inside the type.

```swift
// AVOID: Alerts only ever use one size, but every caller now sees a
// `size` parameter and wonders when to change it.
public struct Alert {
    public init(title: String, size: AlertSize = .regular) { ... }
}
```

```swift
// PREFER: The fixed decision stays an implementation detail.
public struct Alert {
    public init(title: String) { ... }
}
```

## Don't pass what can be derived

Don't pass a value that the function can read from an argument it already receives, such as the environment, or compute from another parameter. Remove such parameters when a refactor makes them redundant.

```swift
// AVOID: `scale` is already in the environment the function receives, so
// the two can disagree.
func padding(in environment: EnvironmentValues, scale: ContentScale) -> Double
```

```swift
// PREFER
func padding(in environment: EnvironmentValues) -> Double {
    let scale = environment.contentScale
    ...
}
```

## One requirement, not several overlapping ones

When several members answer slightly different versions of the same question, collapse them into one member that covers the need. Do the same for near-duplicate enum cases and overloads.

```swift
// AVOID: Three members that callers have to keep consistent with each other.
protocol IconSource {
    var symbol: Symbol? { get }
    var providesSymbol: Bool { get }
    func resolveSymbol(in environment: EnvironmentValues) -> Symbol?
}
```

```swift
// PREFER
protocol IconSource {
    func resolveSymbol(in environment: EnvironmentValues) -> Symbol?
}
```

When a result depends on context, expose a method that takes the context, such as `resolve(in:)`, rather than a property. When several requirements each return part of an answer, return one richer value from a single method.

## Answer the question callers ask

If callers only ever use a returned collection for one query, have the method answer that query directly.

```swift
// AVOID: Every caller immediately calls `contains` on the result.
func enabledFeatures(in configuration: Configuration) -> Set<Feature>
```

```swift
// PREFER
func isEnabled(_ feature: Feature, in configuration: Configuration) -> Bool
```

Be deliberate about returning unordered collections. If callers will iterate the result, return it in a defined order.

## One way to do each thing

Don't add a factory method or convenience initializer alongside an existing mechanism that already covers the case. Two routes to the same result double the API to document and drift apart over time.

## Return opaque types from modifiers

Public modifier methods return `some Protocol`, not concrete wrapper types such as `ModifiedContent`. The concrete type is an implementation detail; exposing it freezes it into the API.

```swift
// AVOID
extension Shape {
    public func outlined(width: Double) -> OutlinedShape<Self> { ... }
}
```

```swift
// PREFER
extension Shape {
    public func outlined(width: Double) -> some Shape { ... }
}
```

Where refined protocols matter to call sites, a modifier method returns the protocol that it's declared on, so that a modified value can still be used where the refined type is required. Call sites never pass a modifier to the general `modifier(_:)` method to keep the refined type. If no convenience method returns the type that a call site needs, add one. Only convenience methods call `modifier(_:)`.

The general `environment(_:_:)` method isn't a substitute for a convenience method either. Where an environment value has a method that sets it, call that method, and if its result loses the refined type, declare it on the refined protocol too. The named method says what is being set and keeps the key path out of call sites. Call `environment(_:_:)` directly only for a value that has no method of its own.

Write these methods by hand, as call sites need them. Don't generate or copy every modifier onto every refined protocol, because most of the copies would never be used. Add a method that nothing uses yet only if leaving it out would be a noticeable gap, either across sibling protocols or in a group of related methods on one protocol, so that clients in other packages don't need an upstream change for each method they reach for.

```swift
// AVOID: The call site has to know which modifier type to use.
title.modifier(PaddingModifier(amount: 8))
```

```swift
// PREFER: `ModifiedContent` conforms to `TextContent` when its content
// does, so each method can return its own protocol.
extension Content {
    public func padded(by amount: Double) -> some Content {
        modifier(PaddingModifier(amount: amount))
    }
}

extension TextContent {
    public func padded(by amount: Double) -> some TextContent {
        modifier(PaddingModifier(amount: amount))
    }
}

title.padded(by: 8)
```

Prefer typed results over strings: a method that returns `some Variant` can be checked by the compiler, and one that returns `String` can't.

## Keep sibling APIs symmetric

Parallel types use the same argument labels, the same parameter order, and the same method shapes. If one kind of content has a `make…` method of a given shape, give its analogue the same shape. Keep argument order the same across siblings even when an external specification lists it differently.
