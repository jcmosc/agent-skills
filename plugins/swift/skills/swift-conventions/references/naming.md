# Naming

A name is the first, and often the only, documentation a reader sees. Names here are expected to be exact: a name that is approximately right will mislead someone who trusts it.

## Name exactly what it is

A name must describe precisely what the thing holds or does, including its cardinality. If a generic type is reused for something its name doesn't fit, rename it.

```swift
// AVOID: The property is true for any non-empty bin, not only full ones.
var isFull: Bool { count > 0 }
```

```swift
// PREFER
var isOccupied: Bool { count > 0 }
```

A type that holds one choice is not a "collection", and a name containing "group" should say what is grouped. Use singular and plural names to match the contents.

## Types say what; properties say how

A type is named for what it *is*. A property is named for how, where, or why it is used. Don't fold usage qualifiers into type names.

```swift
// AVOID
struct ChangedSettings: OptionSet { ... }
var changedSettings: ChangedSettings
```

```swift
// PREFER
struct Settings: OptionSet { ... }
var changedSettings: Settings
```

The same goes for the role that a value plays in an algorithm, such as `Candidate`, `Input` or `Match`. Name the type for the thing itself, and leave the role to the variable or parameter. Use the role as the type's name only if the type models the role, such as a search match that stores its range and score.

```swift
// AVOID: The name says which step of a lookup uses the value, not that it's an address.
struct Candidate { var street: String; var city: String }
func candidates(for text: String) -> [Candidate]
```

```swift
// PREFER
struct Address { var street: String; var city: String }
let candidates = Address.parse(text)
```

Keep qualifiers in a property name while they still carry meaning (`changedDebugSettings`, not `changedSettings`, if other changed settings exist).

## Don't overload a term

If a word already means something in the codebase, don't use it for a second concept. Pick a distinct word. The same goes for prefixes and suffixes that mark a type's role. If `Styled…` names the types that a style's `makeBody(configuration:)` returns, don't also use it for the type that the style is applied to.

The converse holds too: one concept has one word, in names and in documentation. If a case for rejected files is called `unsupported`, the property that tests for it is `isSupported`, not `isHandled`. A second word makes the reader look for a difference that isn't there. This includes the doc comments of a type's own members: describe a `property` as a property, not as a "part", and keep the word that the surrounding documentation already uses for the concept rather than paraphrasing it, such as "appearance" for a variant. A name built from another type's name keeps that name's form: a type derived from a `LayoutDescriptor` isn't a `DescribedLayout`, because a changed form reads as a different concept.

```swift
// AVOID: "level" already means nesting depth throughout the module.
enum Emphasis {
    case level(Int)
}
```

```swift
// PREFER
enum Emphasis {
    case tier(Int)
}
```

## Use the term of art

Use the vocabulary of the domain or specification being modeled, such as a grammar's production names or an accessibility standard's terms. Take it from the terms that the domain's users and documentation use, not from the internals of one implementation, whose names often describe a step in its process. Don't substitute near-synonyms, and never invent jargon. When a name matches a well-known term elsewhere in the Swift ecosystem, such as a standard library or swift-algorithms function, make sure it means the same thing or choose another name. The same goes for a name that follows the pattern of a well-known one: in a library modeled on SwiftUI, `EquatableChart` reads as the counterpart of `EquatableView`, which skips updates when its value is unchanged, so a chart that can merely be compared needs another name.

When several terms of art could apply, choose the one whose definition is what the thing is. Don't choose a term for the mechanism that produces the thing, such as `Merged` for declarations a generator writes by combining partial ones: the merge is how they're made, not what they are, and they're `Synthesized`. Rule out a term whose definition contradicts the thing, too: an `Implicit` declaration is one the output never writes. In a domain without a term for an operation, name the operation for what it means in that domain, not for its effect on the data: a helper that keeps a scope's symbols from reaching outer scopes binds them (`bindingSymbols()`), whereas `removingSymbols()` only describes what happens to a collection.

## Follow Apple vocabulary

- Spell out case names the way SwiftUI does: `small`, `medium`, `extraLarge`, not `sm`, `md`, `xl`.
- Name a type that chooses how something visibly responds to a state for the state followed by `Effect`, as `HoverEffect` and `SymbolEffect` are, and name its cases with verbs for what happens, as `.highlight`, `.lift` and `.bounce` are: `DisabledEffect.dim`, not `.dimmed`, which names the result rather than the effect. Name the part that changes when the verb alone is vague (`adjustBackground`). Prefer a verb that says what is done to a vague one: `DisabledEffect.tint` sets the disabled colors, where `recolor` says only that some color changes. Leave out a value that the type already implies, so `tint` needs no `Disabled`, because no other color makes sense for a disabled effect. Add the value only when the type admits several, such as a theme's tint and its accent. Don't repeat the type's own word in a case, so a `HighlightEffect` has no `.highlight`.
- Follow the Swift API Design Guidelines: use the `form` prefix for in-place mutating methods, and labels with standard-library precedent, such as `offsetBy:` rather than `by:` when the integer could be misread as a factor.
- Shape signatures like their Apple analogues, for example `value(at:relativeTo:)` in the style of `UnitCurve`.
- Use the standard library's and Apple's phrasing for common qualifiers, not a synonym, because readers already know what it promises. An operation that does its work only when it's necessary ends in `IfNeeded`, as `layoutIfNeeded()` does: `quotedIfNeeded()`, not `quotedWhereNeeded()` or `quotedWhenNecessary()`.
- Use standard words: a `Predicate` with `evaluate(in:)`, not a `Condition` with `isSatisfied`.
- A value that describes something by its attributes, so that the thing can be made from it, is a `…Descriptor`, as `UIFontDescriptor` and SwiftData's `FetchDescriptor` are: `ColorDescriptor`, not `ColorParts`, `ColorSpec` or `ColorAttributes`. A value that only identifies an existing thing so it can be looked up is an identifier or key instead.
- Don't abbreviate package, target, or directory names (`Documentation`, not `Docs`).
- A macro may share its protocol's name, as `@Observable` and `Observable` do.

```swift
// AVOID
mutating func scale(_ steps: Int)
```

```swift
// PREFER
mutating func formOffset(by steps: Int)
func offset(by steps: Int) -> Self
```

## Prefixes and suffixes

- Don't prefix type names with the module name or with context that is already implicit. In a module named `Charts`, write `Axis`, not `ChartsAxis`.
- Don't stack qualifier prefixes such as `SystemDefault…`.
- Add a qualifier only to tell a type apart from a sibling. If the only wrapper for a footer holds text, call it `Footer<Text>`, not `TextFooter<Text>`: the generic parameter already says what it holds. A qualifier that names something every instance of the concept has tells nothing apart either: a type that places a form field is not a `FieldWithLabel` when every field has a label. The same goes for generic parameters: one that stands for a row is `Row`, not `RowView`, because its constraint already says that it's a view. Qualify it only when another `Row` is in scope.
- A type keeps the name of what it models even when a module it imports has a type of the same name. Write the module selector where the module's own code means the imported type, `Markup::Text`, instead of adding a suffix such as `Component` or `View` to the new type. A suffix added only to avoid the collision tells the type apart from nothing in its own domain, and its clients, who rarely import both modules, read it as part of what the type is.
- Top-level types need fully qualifying names. A type nested in a namespace can drop the prefix that the namespace supplies.
- A caseless `enum` that is only a namespace has a plural name, as Foundation's `PredicateExpressions` does, because it stands for the collection of types inside it: `Transitions.Fade`, not `Transition.Fade`. A singular name reads as a type that can have values. A type that has values of its own keeps the name of what one value is, even if other types are nested in it.
- Related types share a common prefix, or are nested in the type that they belong to. Choose one for the whole group. If `Invoices.Line` is nested and its sibling is a top-level `InvoiceAddress`, readers look for a difference between the two that isn't there. A nested type drops the prefix, because its parent's name already says it.
- Put a qualifier before the whole name it qualifies, as an English adjective goes before its noun, even when that name has several words: a list in brackets is `BracketedListSyntax`, not `ListBracketedSyntax`. Read in order, the name then says what kind of thing it is, and the base name stays intact as its suffix.
- Concrete conformers share the protocol's name as a suffix: `ProminentButtonStyle` and `PlainButtonStyle` both conform to `ButtonStyle`. Because of that, the suffix says that a type can be used wherever the family can. A type that only holds, describes or refers to a member of the family ends in a noun for what it is instead: the record of a style that was registered is a `ButtonStyleRegistration`, not a `RegisteredButtonStyle`. A wrapper that conforms itself, such as `AnyButtonStyle`, keeps the suffix.
- A style's static accessor matches its type name: `PlainBadgeStyle` is `.plain`, and `DefaultBadgeStyle` is `.default`.
- Name a style for what it does. `Plain…Style` produces the least-adorned output possible, which isn't necessarily its content unchanged: statements with semicolons only where they're required are plain. `Automatic…Style` delegates to another style, chosen by some condition. The style that applies when none is set, and is neither, is `Default…Style`.

## Don't name things after one consumer or inspiration

Name a general concept for what it does, not for the one backend or consumer that uses it today, and not for the product or library that inspired it. Avoid vague words such as "arbitrary": prefer `custom`, or a name that describes the content, such as `attribute(name:value:)`.

This includes the languages and formats that a generic layer serves. In a layer that knows nothing about them, such as a pretty-printer or a text renderer, name a concept for its effect in that layer, not with one client language's term, and not with the terms of a well-known model such as the DOM's block and inline. The borrowed term carries that language's meaning, which can differ from what the layer does with the value, and it reads as wrong to clients written in other languages.

```swift
// AVOID: A renderer for any markup, using HTML's element names for how text flows.
enum Flow {
    case div
    case span
}
```

```swift
// PREFER: Named for what the renderer does with the text.
enum Flow {
    /// Shares a line with the text around it.
    case sameLine
    /// On lines of its own.
    case separateLine
}
```

Don't use implementation vocabulary in protocol APIs or documentation. For example, don't say "case" when conformers need not be enums.

## Name SPI groups after what they expose

Name an `@_spi` group after what it exposes, not who will use it, in the way swift-syntax names `@_spi(RawSyntax)`.

```swift
// AVOID
@_spi(PluginAuthors)
```

```swift
// PREFER
@_spi(RawStorage)
```

## Name a value kept for restoring as old or saved

A value captured so that it can be put back later is `old…` when the same lexical scope restores it, usually in a `defer`, and `saved…` when it's stored somewhere and restored elsewhere, such as a field set when a lock is taken and restored when it's released. Don't call it `enclosing…`, `parent…` or `outer…`. Those words describe a fixed relationship between two things, but this value is only whatever happened to be current when it was captured.

```swift
// AVOID: The context isn't a parent of anything. It's the one that was current.
let parentContext = Context.current
Context.current = context
defer { Context.current = parentContext }
```

```swift
// PREFER
let oldContext = Context.current
Context.current = context
defer { Context.current = oldContext }
```

```swift
// PREFER: Restored in another function, so it's kept as saved state.
func lock() {
    mutex.lock()
    savedContext = Context.current
    Context.current = context
}

func unlock() {
    Context.current = savedContext
    mutex.unlock()
}
```

## Rename completely

When the concept behind a name changes, rename it. When you rename, change every occurrence: identifiers, doc comments, code comments, tests, test targets, source files, and directories. Keep names consistent across parallel types and parallel directories.

## Concise, and US English

Prefer concise identifiers to long descriptive phrases. Use US English spelling everywhere, for example `color` and `canceled`.
