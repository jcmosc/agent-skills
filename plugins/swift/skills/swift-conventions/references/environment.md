# Environment-Driven Design

In code that follows the SwiftUI model, values that depend on context flow through an environment rather than being fixed at the call site. This keeps values accurate when a theme or configuration changes, and gives clients one place to customize behavior.

## Read contextual values from the environment

If a value is conceptually environmental, such as a theme value, a scale, a metric, or a size class, read it from the environment. Don't hard-code it, and don't pass it through function parameters by hand.

This includes the names of entries that a theme can rename or redefine. To find the entry that has a given value, search the environment's entries by value instead of assuming its default name.

```swift
// AVOID: The radius is fixed here and silently diverges from the theme.
func cornerRadius(for size: ControlSize) -> Double {
    size == .large ? 12 : 8
}
```

```swift
// PREFER: The value comes from a provider in the environment, so changing
// the theme changes every control consistently.
extension EnvironmentValues {
    @Entry var controlMetrics: any ControlMetrics = StandardControlMetrics()
}

func cornerRadius(in environment: EnvironmentValues) -> Double {
    environment.controlMetrics.cornerRadius(for: environment.controlSize)
}
```

Apply the pattern to every similar type. A configuration value that is environmental for four types and hard-coded for the fifth is a bug waiting to happen.

## Name a value passed down for where it's set

An environment value, or any other contextual input that a subtree inherits, states a fact about the place that sets it, in that place's terms. It doesn't say what one reader deep in the subtree should do with it. Each reader decides its own behavior from the fact, so a new reader can use the same value, and the name still makes sense at the call site that sets it, where the reader isn't visible.

```swift
// AVOID: The table view sets a value named after the effect on one descendant.
.environment(\.hidesRowSeparators, true)
```

```swift
// PREFER: The value says where the subtree is, and each row chooses
// what that means for it.
.environment(\.isInsideSidebar, true)
```

Name the value for what it is, not for the feature or subtree that sets or reads it, and not after one particular value it holds. This holds even when only one context uses it today. A context in the name, such as `previewTheme` or `onboardingUserName`, ties the value to that context. A reader elsewhere then needs a second value for the same fact, and the name stops being accurate once another context sets it.

```swift
// AVOID: Named after the one feature that sets it.
@Entry var previewDocumentURL: URL? = nil
```

```swift
// PREFER: Named for what it holds, wherever it's set.
@Entry var documentURL: URL? = nil
```

## Give each component its own setting for every shared one

When a setting applies to every component of a kind, such as how controls show focus, give each component that reads it a setting of its own too, named for the component, and let the component's setting take precedence over the shared one. Do this for every shared setting the component reads, even when no design has a reason to set the components differently. The component then reads only its own settings and states its fallbacks in one place, so its file describes it in its own terms, and a later need to set one component differently needs no change to its code.

This applies to settings that configure a component. A value that describes the surrounding context, such as the platform, the scale or where output is written, stays shared, because there is nothing about the component to set differently.

```swift
// AVOID: The row reads the shared setting directly, so it has no setting of its own.
extension EnvironmentValues {
    @Entry var focusStyle: FocusStyle? = nil
}

struct Row {
    @Environment(\.focusStyle) var focusStyle
}
```

```swift
// PREFER: The row has its own setting, which falls back to the shared one and then to its default.
extension EnvironmentValues {
    @Entry var focusStyle: FocusStyle? = nil
    @Entry var rowFocusStyle: FocusStyle? = nil

    var rowStateStyles: Row.StateStyles {
        Row.StateStyles(focus: rowFocusStyle ?? focusStyle ?? .ring)
    }
}
```

## Name a derived value for what it holds

A computed environment property that derives a value from stored ones, such as a setting with its fallback applied, is named for what its readers get, like any other environment value. Words that describe how it was derived, such as `resolved`, `effective` or `computed`, say nothing to the reader, and `resolved` also suggests the concrete form that `resolve(in:)` returns, which an environment value isn't. When the plain name belongs to the stored setting, name the derived value for what the reader needs, often a group of values in a type of its own.

```swift
// AVOID: The name describes the fallback, not what the reader gets.
extension EnvironmentValues {
    @Entry var rowHighlightStyle: HighlightStyle? = nil

    var resolvedRowHighlightStyle: HighlightStyle {
        rowHighlightStyle ?? highlightStyle ?? .fill
    }
}
```

```swift
// PREFER: The derived value is named for what it holds: everything a row needs
// to show its states.
extension EnvironmentValues {
    @Entry var rowHighlightStyle: HighlightStyle? = nil

    var rowStateStyles: Row.StateStyles {
        Row.StateStyles(highlight: rowHighlightStyle ?? highlightStyle ?? .fill, ...)
    }
}
```

## Model the configuration that a value comes from

An environment value is something real in the domain, such as a setting of a configuration file, a project or a device, not a piece of output that one reader happens to need. Model that thing as its own type, with each of its parts in its own terms, and let the reader derive what it needs from it. A string that one site assembles and another splices into output skips the model. It can't be checked, a second reader can't use it, and it breaks as soon as the real configuration takes a form that the string didn't anticipate.

```swift
// AVOID: A prefix that the reader joins to a path, standing in for the app's import configuration.
extension EnvironmentValues {
    @Entry var componentsImportPrefix: String = "@/components"
}
```

```swift
// PREFER: The app's configuration as it's written, from which the reader resolves an import.
struct AliasMapping {
    var pattern: String
    var targets: [String]
}

struct ExampleApp {
    var aliases: [AliasMapping]
    var componentsDirectory: String
}

extension EnvironmentValues {
    @Entry var exampleApp: ExampleApp = ...
}
```

## Stop a value at the reader it's meant for

Some inherited values describe only the nearest reader below the place that sets them, such as whether a list's rows are its first row, not whether a nested list's rows are. Make that reader withhold the value from the subtree it builds, so that it never reaches a nested reader of the same kind. Don't leave the value flowing and have siblings or call sites cancel it with a neutral value: every such site is one a later change can forget, and a literal that exists only to undo something makes the API look wrong where it's called.

This applies only to values scoped to one level. A value that describes the whole subtree, such as a theme or a scale, keeps flowing, and a subtree that needs a different one sets its own.

```swift
// AVOID: The row's nested content has to switch off a value meant only for the row.
Row(isFirst: isFirst) {
    title
    detail.firstRow(false)
}
```

```swift
// PREFER: The row reads the value around all of its content, and the content
// it builds starts without it.
FirstRowReader { isFirst in
    Row(isFirst: isFirst) {
        title
        detail
    }
}
```

## Resolve in the environment you're given

A provider derives its value from the environment it's handed. It doesn't copy the environment, set a value in the copy and resolve something else in it as if an ancestor had set that value. Doing so fakes a fact about the place above the reader. No other reader in the subtree sees it, and the fallback is hidden inside resolution instead of stated where the value is read. Apply the fallback where the value is read and choose the result from it. If a whole subtree should see the value, the component that establishes that context sets it for its subtree.

```swift
// AVOID: Resolves the base color as if an ancestor had set the tint.
func resolve(in environment: EnvironmentValues) -> Color.Resolved {
    var environment = environment
    environment.tint = environment.tint ?? environment.defaultControlTint
    return base.resolve(in: environment)
}
```

```swift
// PREFER: Reads the fallback and picks that tint's color.
func delegate(in environment: EnvironmentValues) -> Color {
    .fillBackground(of: environment.tint ?? environment.defaultControlTint)
}
```

## Construct providers only where you set them

Create an environment-configurable provider only at the point where its environment value is set. Everywhere else, read it from the environment. Put the behavior inside the provider, not in accessor or glue code around it.

Clients customize behavior by setting environment values, not by conforming their own types to internal protocols.

## Model absence with Optional and a default provider

Don't add a `none` or `unspecified` case to a value type to mean "use the default". That makes the type secretly optional everywhere it's used. Store an optional in the environment and fall back to a default provider when it is `nil`, as SwiftUI does with its accent color.

```swift
// AVOID: Every use of `Tint` now has to handle a case that isn't a tint.
enum Tint {
    case none
    case color(Color)
}
```

```swift
// PREFER: `nil` means "not set", and a default provider supplies the
// fallback.
extension EnvironmentValues {
    @Entry var tint: Color? = nil
}

struct DefaultTintProvider {
    func tint(in environment: EnvironmentValues) -> Color {
        environment.tint ?? environment.palette.accent
    }
}
```

Reserve the `Default` prefix for providers like this one, which supply a value when an explicit environment value is `nil`.

Use the adaptable type for both the environment value and its default provider, not its resolved form, so that either can be a value that itself depends on the environment, such as another token. Only the code that needs a concrete value resolves it. Return the resolved form only where resolving is the method's purpose, such as `resolve(in:)`.

```swift
// AVOID: The provider has to resolve the fallback itself, and the result
// can't be used where a `Color` is expected.
protocol DefaultTintProvider {
    func tint(in environment: EnvironmentValues) -> Color.Resolved
}
```

```swift
// PREFER: The fallback is an ordinary `Color`, resolved where it's used.
protocol DefaultTintProvider {
    func tint(in environment: EnvironmentValues) -> Color
}
```

## Follow SwiftUI's shapes for environment types

- Model environment-dependent types on `EnvironmentalModifier`, with a `resolve(in:)` method.
- Model custom keyed values on `EnvironmentKey`: a key protocol with a `Value` associated type, with keys declared as structs.
- Provide a subscript keyed by your key protocol that mirrors `EnvironmentValues[Key.self]`.

```swift
protocol AppearanceTraitKey {
    associatedtype Value: Hashable
    static var defaultValue: Value { get }
}

struct ContrastKey: AppearanceTraitKey {
    static let defaultValue = Contrast.standard
}

extension EnvironmentValues {
    subscript<Key: AppearanceTraitKey>(trait key: Key.Type) -> Key.Value {
        get { ... }
        set { ... }
    }
}
```

## Compute a default, don't replace the setting

When a rule can derive a set of values, such as theme colors computed from a palette, the rule supplies the default of each setting. It doesn't take the settings' place. Keep the configuration type with a property for every value, and make the rule the default of each property, so a caller can still override one value and keep the rule for the rest. Removing the settings in favor of the rule leaves a caller who disagrees with one value no choice but to replace the whole rule.

```swift
// AVOID: The rule is the only source, so one color can't be changed on its own.
extension Color {
    static var accentForeground: Color { .derived(.accent, .foreground) }
}
```

```swift
// PREFER: The rule is each setting's default.
struct AccentColors {
    var foreground: Color = .derived(.accent, .foreground)
    var background: Color = .derived(.accent, .background)
}
```

## Keep library defaults unopinionated

A library's default values should be the most basic and least opinionated. Don't encode one consumer's conventions into the library's defaults. Keep a particular consumer's configuration separate from the library's.

## Keep opaque values opaque

If a value type is opaque, get its concrete value or compare it by resolving it through the environment first. Don't add properties that expose its internal representation.

```swift
// AVOID
if breakpoint.pointValue > 600 { ... }
```

```swift
// PREFER
if breakpoint.resolve(in: environment) > 600 { ... }
```
