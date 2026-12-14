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
