# Domain Modeling

Types and modules should follow the concepts of the domain, not the accidents of the current call sites. A design organized around concepts stays coherent as requirements change. A design organized around which code happens to look alike today falls apart the first time two callers diverge.

## Draw boundaries where the domain draws them

Each module, type, or function owns one concept, and its interface is expressed in that concept's terms. Signs that an abstraction has crossed a boundary:

- It takes a flag that selects one caller's behavior.
- It imports types it has no conceptual reason to know about.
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

## Deduplication is a means, not a goal

Share code only when it represents the same concept, not just when it looks alike. Extract shared code once it has a meaningful name, a single owner, and a reason to change that all its users share. Accept some repeated conversion, validation, or setup at a boundary when that keeps each side self-contained. Don't add a module or type only to share a few lines of setup between otherwise independent targets, such as several executables that each configure the same library slightly differently.

The exception is logic that encodes the same rule or invariant. Consolidate it immediately, because diverging copies of a rule are a defect.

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

Take what a concept contains from the same documentation. If the system's reference model puts a part inside a concept, such as a parser's syntax tree putting a statement's terminating semicolon inside the statement, then a type that writes the two together is that concept, not an adapter or an exception to it.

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

## Write the general case

When it makes the code simpler, write logic for the general case even if only a special case occurs in practice today. Code that assumes "this never happens" tends to grow guards and comments explaining why.

## Don't couple concepts that merely coincide

If two sets happen to contain the same members today, don't derive one from the other unless that relationship is inherent. Model them independently so either can change.

## Don't over-engineer for concerns the caller owns

If coordinating something is the caller's responsibility, expose the minimal primitive it needs, such as a static starting offset, rather than building allocation or registration machinery on its behalf. Prefer simple static schemes, such as reserved ranges, when real usage is simple.
