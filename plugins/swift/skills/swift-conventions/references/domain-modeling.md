# Domain Modeling

Types and modules should follow the concepts of the domain, not the accidents of the current call sites. A design organized around concepts stays coherent as requirements change. A design organized around which code happens to look alike today falls apart the first time two callers diverge.

## Settle the model before the mechanism

Work out the problem in the domain's own terms first: which concepts exist, what each one knows, and which one is responsible for each decision. Only then look for the types and mechanisms that express it. A design that starts from what is easy to change in the code puts a decision wherever the data happens to be, and then needs more machinery to get the data there.

Suppose a label must shorten its text in a compact toolbar. The toolbar knows that it's compact, and the label knows how to shorten itself. So the toolbar states its size and the label decides what to show. Nothing has to travel from the label back to the toolbar.

- Give information only the directions that the responsibilities call for. Before copying the shape of a neighboring subsystem, check that this problem has the same shape. Layout needs a negotiation because a parent can't place a child without knowing its size. A problem where only the parent knows something needs no reply.
- Don't complicate the model only to detect its misuse. If a caller can leave out a fact that only it knows, document that it must state it, rather than adding a second flow of information to catch the omission. Where the type system can rule out the mistake, let it.
- When the model changes, remove every type, overload and parameter that only the previous one needed.

Compare designs by how well they match the problem, and only then by how much code they change. A fix that stays within a sound model doesn't need this.

## Design the foundation before what builds on it

When one part of a design constrains others, settle it before designing the parts that depend on it. Its decisions are then fixed inputs to the dependent parts. Designed together, the dependent parts' needs pull the foundation out of shape, and its own design can't be seen apart from theirs.

Suppose some values are derived from others. Design how a plain value is represented and composed first, as if nothing were derived. The derived values then build on that API instead of shaping it. If a dependent part turns out to be impossible on the foundation, that shows the foundation is wrong: change it then, for that reason.

## Build on the architecture that exists

Once the model is clear, express each part with the mechanism the codebase already has for that role. If every control already gets its appearance through one style type, a new appearance rule belongs in that type, not in a second mechanism beside it.

When something doesn't go through the established mechanism, that gap is the problem to fix. Bring the exception under the mechanism instead of designing around it, because a design that accommodates one exception makes every other case pay for it. Replace the mechanism only when the model shows that its role is wrong, not because one case doesn't use it yet.

## Migrate a family of types completely

Related types that play the same role follow one convention. When some of them move to a new one, such as a new namespace, representation or protocol, the whole family moves in the same change and the old form goes. A family split between two conventions makes readers look for a difference that isn't there, and every new member has to pick a side.

Decide who belongs by role, not by which types the change happened to make unused. Types that only share a namespace or a folder with the family, but do a different job, stay as they are.

```swift
// AVOID: One event still wraps the old payload, while its siblings hold their own fields.
enum Event {
    struct Opened { var payload: Payload.Opened }
    struct Closed { var reason: String }
}
```

```swift
// PREFER: Every event holds its own fields, and the old payload types are gone.
enum Event {
    struct Opened { var url: URL }
    struct Closed { var reason: String }
}
```

## Draw boundaries where the domain draws them

Each module, type, or function owns one concept, and its interface is expressed in that concept's terms. Signs that an abstraction has crossed a boundary:

- It takes a flag that selects one caller's behavior.
- It imports types it has no conceptual reason to know about.
- It resets or passes along a value that belongs to another concept. The type that sets a value is the one that limits how far it reaches.
- It carries data that only a different use case reads, because that data happens to come from the same place. A type that describes a page's layout doesn't also hold the fonts to bundle with the app.
- A change made for one caller affects unrelated callers.

```swift
// AVOID: A shared helper that branches on which caller it is serving.
func formattedLabel(for value: Double, isAxis: Bool) -> String
```

```swift
// PREFER: Each concept owns its own presentation, even if the bodies are
// similar today.
extension ChartAxis {
    func label(for value: Double) -> String { ... }
}

extension Gauge {
    func label(for value: Double) -> String { ... }
}
```

## Model what something is apart from what it's used for

A type that represents a thing is complete and makes sense without knowing who reads it. What one use case needs from it, such as a key to merge by, belongs to that use case, which derives its own values from the representation. When one type does both, it ends up with fields that are empty until a later step, names taken from its consumer, and parts left out because the first consumer didn't need them.

```swift
// AVOID: A parsed recipe step that is really an entry of the shopping list.
struct RecipeStep {
    var shoppingItem: String
    var quantityToBuy = 0.0  // Filled in once all recipes are read.
}
```

```swift
// PREFER: The recipe says what the recipe says, and the shopping list works out what it needs.
struct RecipeStep {
    var instruction: String
    var ingredients: [Ingredient]
}

extension ShoppingList {
    init(_ recipes: [Recipe]) { ... }
}
```

## Deduplication is a means, not a goal

Share code only when it represents the same concept, not just when it looks alike. Extract shared code once it has a meaningful name, a single owner, and a reason to change that all its users share. Accept some repeated conversion, validation, or setup at a boundary when that keeps each side self-contained. Don't add a module or type only to share a few lines of setup between otherwise independent targets, such as several executables that each configure the same library slightly differently.

The exception is logic that encodes the same rule or invariant. Consolidate it immediately, because diverging copies of a rule are a defect.

## An extension says something true of the type it extends

A member states a fact about every value of its type, so add one only if the fact holds without knowing the call site. An array of orders doesn't have a customer, even if each order does and one caller happens to pass orders that share one. Shorter code at the call site doesn't justify a member that misstates the model. Write the logic where it's used, or find the concept that does have the property. A collection can have members that describe the collection, such as its total or its elements in a certain order. It can also have one that returns every element of a kind, such as `invoices`. A singular `invoice` would hide that it picks the first or last, so the caller makes that choice where it can be seen: `documents.invoices.first`. A method that searches the elements, such as `invoice(for:)`, hides the same choice if more than one could match, even if its documentation says that it returns the first. Put the question to one element, as `document.isInvoice(for:)`, and let the caller decide what several matches mean.

```swift
// AVOID: Orders don't have one customer. This picks one and hides the rest.
extension [Order] {
    var customer: Customer? { lazy.compactMap(\.customer).first }
}

notify(orders.customer)
```

```swift
// PREFER: Each order has its own customer.
for order in orders {
    notify(order.customer)
}
```

## A wrapper still represents what it wraps

A type that wraps another should still mean the same thing: a validated identifier is still an identifier. Model a new concept as a separate type that *uses* the wrapped one, rather than adding unrelated properties to the wrapper.

```swift
// AVOID: The identifier type has picked up export concerns.
struct ValidatedIdentifier {
    var name: String
    var isExported: Bool
    var exportPrefix: String
}
```

```swift
// PREFER
struct ValidatedIdentifier {
    let name: String
    init?(_ name: String) { ... }
}

struct ExportedSymbol {
    var identifier: ValidatedIdentifier
    var prefix: String
}
```

A specialized type should compose the general type it specializes. A specialized preview wraps a preview, not an unrelated container that changes its meaning.

Likewise, calling something a container implies that its content is passed in, so a container doesn't supply any of that content itself. A child that is a concept in its own right is a separate type, passed in with the rest of the content.

```swift
// AVOID: The container supplies some of its own content.
struct AvatarStack<Content: View>: View {
    @ViewBuilder var content: Content

    var body: some View {
        ZStack(alignment: .bottomTrailing) {
            content
            Circle().fill(.green).frame(width: 8)
        }
    }
}

AvatarStack {
    ProfileImage()
}
```

```swift
// PREFER: All of the content is passed in.
struct AvatarStack<Content: View>: View {
    @ViewBuilder var content: Content

    var body: some View {
        ZStack(alignment: .bottomTrailing) {
            content
        }
    }
}

struct StatusBadge: View {
    var body: some View {
        Circle().fill(.green).frame(width: 8)
    }
}

AvatarStack {
    ProfileImage()
    StatusBadge()
}
```

A type that models a whole made of specific parts, such as a search field with its icon and clear button, isn't a container, and composes those parts itself.

The same holds for a collection: it contains only the elements it models. Values that lie beyond every instance, as infinities lie beyond every number, aren't elements or positions of the collection, so neither the collection nor a search over it represents them. Search with the standard algorithms, such as `first(where:)` or `lastIndex(where:)` on a slice, which return `nil` when nothing matches, and let the caller that knows what lies beyond supply it with `??`.

```swift
// AVOID: The collection has positions it doesn't contain, and a custom search that returns them.
struct Samples: RandomAccessCollection {
    enum Position { case minimum, sample(Int), maximum }
    func firstPosition(after: Position, where: (Double) -> Bool) -> Position { ... }
}
```

```swift
// PREFER: The collection holds its samples, and the caller supplies the bound when the search finds nothing.
struct Samples: RandomAccessCollection { ... }

let level = samples.indices[start...].first { samples[$0] >= threshold }.map(Level.sample) ?? .maximum
```

## Keep core values independent of output formats

Core value types are plain data that describe a value. Conversions to a particular output format live in the layer that produces that output, so the core doesn't change when a new output is added.

```swift
// AVOID: The core type knows how one output format serializes it.
struct Length {
    var value: Double
    var unit: Unit
    var stylesheetText: String { ... }
}
```

```swift
// PREFER: The output layer owns the conversion.
struct Length {
    var value: Double
    var unit: Unit
}

// In the stylesheet output module:
extension StylesheetWriter {
    func text(for length: Length) -> String { ... }
}
```

Keep types faithful to the model they represent. Don't leak a concept from another layer into them, such as an appearance mode into a file-format type.

## Model another system from its documentation

When code models a system it doesn't own, such as a framework, file format or protocol, include only what that system documents for its version: its public concepts, options and defaults. Leave out what its implementation happens to support, such as legacy aliases, deprecated features kept for compatibility, or settings its source reads but never mentions. Undocumented behavior can change in any release, so a model that includes it makes promises the system never made. When the model needs a detail that the documentation doesn't state but documented behavior depends on, keep it out of the public interface.

Take what a concept contains from the same documentation. If the system's reference model puts a part inside a concept, such as a parser's syntax tree putting a statement's terminating semicolon inside the statement, then a type that writes the two together is that concept, not an adapter or an exception to it. The same goes for the members of a category: an enum of a language's binary operators holds what its grammar calls binary operators, not other tokens that happen to be written between two expressions.

Model each concept completely or leave it out. A type named after a documented concept says that it represents that concept, so if it covers only the parts needed so far, it looks finished when it isn't, and a `TODO` inside it doesn't tell callers. Include every documented part of the concepts you model, even those that nothing uses yet. If a concept is too large to model correctly now, leave out the whole concept. Concepts that nothing needs stay out too, because each can be [added later without modifying the others](api-surface.md#grow-by-addition-not-modification).

```swift
// AVOID: Includes a legacy key that the source reads but the documentation doesn't list.
public enum ConfigurationKey: String {
    case timeout
    case retries
    case legacyTimeoutSeconds = "timeout-seconds"
}
```

```swift
// PREFER: Only the documented keys, each documented.
public enum ConfigurationKey: String {
    /// How long to wait for a response, such as `30s`.
    case timeout
    /// How many times to retry a failed request.
    case retries
}
```

## Treat workarounds as a signal

When special cases and workarounds start to accumulate around a type, ask whether the type is missing information. Adding that information to the model usually removes the special cases.

A signature that's hard to write is the same signal. A `typealias` that exists only to name a deep stack of generic wrappers shows that one operation is doing several things, often because the same information is written to several places that then have to agree. Find the one place that should own the information, so that the signature becomes simple by itself. Hiding the stack behind a shorter name or a type eraser leaves the problem in place. An alias that names a concept of the domain isn't a sign of anything.

```swift
// AVOID: Every note is recorded three times, and the alias hides it.
typealias NotedContent<C> = Modified<Modified<Modified<C, PageNotes>, SectionNotes>, WordNotes>
```

```swift
// PREFER: Notes have one owner, and the pages read them from there.
func note(_ note: Note) -> some Content {
    modifier(NoteModifier(note: note))
}
```

## Write the general case

When it makes the code simpler, write logic for the general case even if only a special case occurs in practice today. Code that assumes "this never happens" tends to grow guards and comments explaining why.

The same goes for how many elements a collection holds. Code that takes `first` or `last` because only one element can occur relies on knowledge of whatever filled the collection, and nothing shows it when that changes, even if the access can't crash. Handle every element, so that the code is right for any count. If there really is only ever one, make the type say so by passing the element instead of a collection. Taking `first` is fine when being first is what matters, such as the highest-priority match.

Assuming the count is also fine when a reader can see why it holds, because the code that fills the collection is in the same lexical scope as the access. Even then, check whether the code would read better without the collection.

```swift
// AVOID: Knows that a drop only ever delivers one file, and ignores the rest.
let attachments = drop.files.first.map { [position: $0] } ?? [:]
```

```swift
// PREFER: Right for any number of files.
let attachments = Dictionary(uniqueKeysWithValues: zip(position..., drop.files))
```

## Don't couple concepts that merely coincide

If two sets happen to contain the same members today, don't derive one from the other unless that relationship is inherent. Model them independently so either can change.

## Put guarantees in specific types, not in building blocks

A general building block can often be used in a way that breaks an invariant, such as a reader that could create a dependency cycle. Keep it general, and build a type for each use that can only be used safely. Client code uses those types, and each one guarantees the invariant for its own use. Taking capabilities away from the building block limits its sound uses too, and one unsafe use doesn't show that the whole mechanism is unsound. If no use needs a capability, or none can use it safely, remove it.

## Don't over-engineer for concerns the caller owns

If coordinating something is the caller's responsibility, expose the minimal primitive it needs, such as a static starting offset, rather than building allocation or registration machinery on its behalf. Prefer simple static schemes, such as reserved ranges, when real usage is simple.
