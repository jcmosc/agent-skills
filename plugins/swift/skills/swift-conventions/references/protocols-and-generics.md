# Protocols and Generics

Protocols here describe behavior that has several named implementations. Generics describe code that genuinely works across types. Neither is a tool for code reuse on its own, and neither should be added before there is a concrete need.

## Prefer named conforming types over closure-wrapping structs

A protocol with concrete conforming types gives each behavior a name, a place for documentation, and a type the compiler can check. A struct wrapping a closure gives none of these. A public enum that switches over every behavior is also worse, because it widens the public API with every addition.

```swift
// AVOID
struct SortRule {
    var areInIncreasingOrder: (Item, Item) -> Bool
}
```

```swift
// PREFER
protocol SortRule {
    func areInIncreasingOrder(_ lhs: Item, _ rhs: Item) -> Bool
}

struct ByName: SortRule { ... }
struct ByModificationDate: SortRule { ... }
```

Don't pass arrays of closures as parameters when a structural alternative, such as a protocol or a result builder, exists.

## Make varying behavior a requirement

If conformers need to customize a behavior, declare it as a protocol requirement, with a default implementation if there is a sensible default. A method declared only in a protocol extension is statically dispatched and can't be customized.

```swift
// AVOID: Conformers that implement `fileExtension` are silently ignored
// when called through the protocol.
protocol Exporter {
    func export(_ document: Document) -> Data
}

extension Exporter {
    var fileExtension: String { "dat" }
}
```

```swift
// PREFER
protocol Exporter {
    var fileExtension: String { get }
    func export(_ document: Document) -> Data
}

extension Exporter {
    var fileExtension: String { "dat" }
}
```

Put the primary requirement first and derived or secondary members after it, in the same order in every conformer.

## Express optional capabilities as refined protocols

When only some conformers have a capability, add a refined protocol that declares it and provides defaults for the base requirements. Don't add a requirement to the base protocol that most conformers must stub out.

```swift
// AVOID: Every font source must answer a question that only some can.
protocol FontSource {
    func resolve(in environment: EnvironmentValues) -> ResolvedFont
    func resolveName(in environment: EnvironmentValues) -> FontName?
}
```

```swift
// PREFER
protocol FontSource {
    func resolve(in environment: EnvironmentValues) -> ResolvedFont
}

protocol NamedFontSource: FontSource {
    func resolveName(in environment: EnvironmentValues) -> FontName
}

extension NamedFontSource {
    func resolve(in environment: EnvironmentValues) -> ResolvedFont {
        resolveName(in: environment).resolve(in: environment)
    }
}
```

## Make missing conformances compile errors

Prefer no default implementation over an unconstrained fallback that silently changes behavior. If a type forgets to conform, the compiler should say so.

## Reject invalid combinations at compile time

Use refined protocols and generic constraints so nonsensical combinations don't compile, rather than accepting any conforming type.

```swift
// AVOID: Any filter is accepted, so `Inverted(Inverted(Blur()))` compiles
// even though it has no meaning.
struct Inverted<Base: Filter>: Filter { ... }
```

```swift
// PREFER
protocol InvertibleFilter: Filter {}

struct Inverted<Base: InvertibleFilter>: Filter { ... }
```

When a compile-time check is needed, put it in a generic constraint on an initializer rather than in a new type that exists only to carry the check.

## Conform only when the type really is the thing

Conform a type to a protocol only if it is that kind of thing in its own right. Don't add a conformance just to satisfy a generic constraint somewhere else.

The converse holds too. When a type is one of the standard library's concepts, such as a range of indices or a sequence, conform it to that protocol, even if what it describes lives in another domain, such as a slice of an array in generated code. The type then has the protocol's vocabulary and members, such as `contains(_:)`, instead of near-synonyms written by hand.

The same goes for two representations of one subject, such as views that are rendered and a plain model that is compared or merged. Each type belongs to one of them. A protocol that makes a view also vend the model blurs which one a caller is holding. When an API needs the model, it takes the model as a plain value, and whatever used to vend it becomes a function or property that returns one.

```swift
// AVOID: A view that exists to carry a value of another representation.
protocol ComparableLabel: View {
    var labelModel: LabelModel { get }
}

struct Legend<Label: ComparableLabel>: View {
    init(@ViewBuilder label: () -> Label) { ... }
}
```

```swift
// PREFER: The model is an ordinary argument.
struct Legend: View {
    init(label: LabelModel) { ... }
}
```

Don't add protocols whose only purpose is test introspection, or protocols used only to iterate a small closed set of types. Enumerate that set explicitly instead.

## Prefer associated types and push erasure outward

Use an associated type instead of returning an existential, and let the caller that needs type erasure do it.

```swift
// AVOID
protocol Resolvable {
    func resolve(in environment: EnvironmentValues) -> any ResolvedValue
}
```

```swift
// PREFER
protocol Resolvable {
    associatedtype Resolved
    func resolve(in environment: EnvironmentValues) -> Resolved
}
```

Prefer associated types on an existing protocol over new top-level marker protocols.

## Small per-kind protocols over one catch-all

When different kinds of content need different hooks, give each kind its own small protocol tailored to it. Don't force genuinely different kinds into one uniform shape. When you model a new protocol on an existing one, mirror its requirements and don't add extras.

## Start concrete

Introduce generics only when a second concrete use exists. A generic type with one instantiation adds indirection without benefit.

```swift
// AVOID: A generic container with exactly one use.
struct ScaledValues<Scale: CaseIterable & Hashable, Value> {
    var values: [Scale: Value]
}
```

```swift
// PREFER
struct IconSizes {
    var small: Double
    var medium: Double
    var large: Double
}
```

When a helper does need to be generic over a sequence of elements, make it generic over `Collection` and return indices rather than copying elements into nested arrays.

```swift
// AVOID
func runs(in items: [Item]) -> [[Item]]
```

```swift
// PREFER
func runs<C: Collection>(in items: C) -> [Range<C.Index>] where C.Element == Item
```

## Key paths over closures

When a parameter selects a property, take a key path rather than a closure, and use the same mechanism for analogous inputs. If one input is a key path, its sibling shouldn't be a closure.

## Macros over hand-written boilerplate

When the same structure is written out for many types, consider a macro before introducing a protocol or a closure-based generic wrapper purely for reuse. A macro's expansion should reproduce the structure you would have written by hand. Where a macro exists, use it in client code and tests rather than writing its expansion out.
