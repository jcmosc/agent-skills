# API Surface

Every member of an API is a commitment: it has to be documented, kept consistent with its siblings, and supported. Keep the surface small, and give each concept exactly one way to be expressed.

## Grow by addition, not modification

Design an API so that foreseeable functionality arrives as a new noun, such as a type, modifier or module, and goes away by deleting that noun. Something separate affects only the code that uses it, but a change to an existing noun reaches everything that creates, reads or handles it.

That also decides what to build now. For functionality that nothing uses yet, ask what adding it later would do:

- **Add a new noun.** Leave it out until something needs it, because waiting costs nothing. If it already exists and nothing uses it, remove it.
- **Modify an existing noun.** Look for a design that turns it into an addition. If there isn't one, because the functionality is part of what the noun is, include it from the start.

Foreseeable functionality follows from what the noun represents. A need that someone might conceivably have one day isn't foreseeable, so it doesn't justify a parameter or an option.

```swift
// AVOID: A column's default value is part of the column, so adding it later
// changes `Column` and all the code that creates, compares or writes one.
public struct Column {
    public var name: String
    // TODO: default value
}

// AVOID: Nothing uses indexes yet, and they can be added later without
// touching `Column`.
public struct Index { ... }
```

```swift
// PREFER: `Column` is complete, and `Index` waits until it's needed.
public struct Column {
    public var name: String
    public var defaultValue: Value?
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

The same goes for a modifier chained onto a value. If a type is created from a model that already holds a fact, its initializer takes the fact from there, so that callers don't have to restate it and can't forget to: `Avatar(user)` uses the user's accessibility label, without `.accessibilityLabel(user.name)` at every call. Keep the modifier for values that aren't created from the model.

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

## Create a type with its initializer, not a member of another type

A type represents one strictly defined concept, and its properties describe that concept. To get from one type to another, use an initializer on the result that takes the source. The result then has a name at the call site, and the source doesn't have to know about every type that can be made from it. A property or method that only leads to another type blurs the boundary between the two and invites chains of calls that hide what is being made.

Modifiers are different, because they return a changed version of the same kind of value.

```swift
// AVOID: A report isn't made of charts, so `barChart` doesn't describe it.
extension Report {
    public var barChart: some Content { ... }
}

report.barChart
```

```swift
// PREFER: The chart is its own concept, and says what it's made from.
public struct BarChart: Content {
    public init(_ report: Report) { ... }
}

BarChart(report)
```

## Give each concept its own construct, and compose them

Each initializer, method, modifier or type stands for one concept, and its name says which. Larger concepts are made by composing smaller ones, so a construct can use as many others as its own concept is made of. What matters is whether the result is what the name promises, not how many things the body does.

A construct that does more than its name says mixes two concepts. Callers can't have one without the other, and nothing at the call site shows that the second is there. Separate those, and compose them in the construct whose concept includes both. Don't push the composition out to every call site, where a caller can leave out a part that the concept needs.

```swift
// AVOID: A link to a page is one concept and tracking is another, but this
// name only promises the link.
extension Link {
    init(_ page: Page) {
        self.init(page.title, destination: page.url, campaign: page.campaign)
    }
}
```

```swift
// PREFER: The link and the tracking are separate. A promotion is by definition
// a tracked link, so it composes them, and its callers don't have to.
extension Link {
    init(_ page: Page) {
        self.init(page.title, destination: page.url)
    }
}

struct Promotion: Content {
    var page: Page

    var body: some Content {
        Link(page)
            .tracking(page.campaign)
    }
}
```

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

Declare a modifier, public or internal, on the most specific protocol that describes everything it applies to, not on the general one that happens to compile. If no protocol is that specific, declare it on the concrete type. A modifier that only makes sense for text belongs on `TextContent`, so that it can't be called on, or suggested for, content it has no meaning for. If a call site has lost the refined type, fix that instead of widening the modifier. Modifiers that apply to any content, such as padding, stay on the general protocol.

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

Methods that do the same thing for different kinds of value also take the same kind of argument. If `attach` takes a view builder for two kinds of attachment and a model value for a third, callers have to learn which kind goes with which form, and the odd one out looks different for a reason that they can't see. Choose one form that can express every kind. Information that only some kinds need, and that the form has no place for, goes in a modifier on the argument instead of a different type of argument, so that the form stays the same and types used only for passing it stay internal.

```swift
// AVOID: Two attachments are content, and the third is a public model value
// that exists to carry a priority.
func attach(@ContentBuilder _ caption: () -> Caption) -> some Content
func attach(@ContentBuilder _ legend: () -> Legend) -> some Content
func attach(_ source: Attachments.Source) -> some Content
```

```swift
// PREFER: Every attachment is content, and a modifier adds the priority.
func attach(@ContentBuilder _ caption: () -> Caption) -> some Content
func attach(@ContentBuilder _ legend: () -> Legend) -> some Content
func attach(@ContentBuilder _ source: () -> Source) -> some Content

chart.attach {
    SourceNote("Survey").attachmentPriority(1)
}
```

## Hand a builder closure one configuration value

A type that calls a caller's builder closure with what it provides, as a style's `makeBody(configuration:)` does, hands it a single value named for the type: `Gallery` hands a `GalleryConfiguration`. The configuration names each part at the call site, and a part added later is a new property instead of a new closure parameter that breaks every caller. Give every type of that kind its own configuration, including internal ones, so that siblings have the same shape.

Content that the configuration holds for the caller to place, such as the type's own content, is a non-generic placeholder type, like a style configuration's `Content`, so that the configuration doesn't become generic over the caller's content.

A closure that receives one value that's already a concept of its own, such as the value of a preference that it reads, takes that value directly.

```swift
// AVOID: Positional parameters, and a configuration that would be generic over the content.
public struct Gallery<Content, Layout> {
    public init(
        @ContentBuilder content: () -> Content,
        @ContentBuilder layout: @escaping (Captions, Thumbnails, Placeholder<Content>) -> Layout
    )
}
```

```swift
// PREFER
public struct Gallery<Content, Layout> {
    public init(
        @ContentBuilder content: () -> Content,
        @ContentBuilder layout: @escaping (GalleryConfiguration) -> Layout
    )
}

public struct GalleryConfiguration {
    public struct Content: ContentAlias { ... }

    public var captions: Captions
    public var thumbnails: Thumbnails
    public var content: Content { Content() }
}
```
