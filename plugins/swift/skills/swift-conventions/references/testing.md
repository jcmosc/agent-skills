# Testing

Tests verify the behavior of the code, not the particular values it happens to be configured with. A small number of behavioral tests, plus an end-to-end test that exercises real output, catches more regressions than an exhaustive table of values.

## Test mechanics, not configured values

```swift
// AVOID: Pins a configured value. It fails whenever the theme is tuned,
// and passes even if the resolution mechanism is broken.
@Test func mediumPaddingIsTwelve() {
    #expect(Theme.standard.padding(for: .medium) == 12)
}
```

```swift
// PREFER: Tests the mechanism, independent of the configured values.
@Test func paddingFollowsTheEnvironmentOverride() {
    var environment = EnvironmentValues()
    environment.spacingUnit = 5
    #expect(Padding.medium.resolve(in: environment) == 3 * 5)
}
```

Don't test every permutation of inputs. Cover the distinct behaviors, and rely on an end-to-end test that renders real examples.

## Every fix has a regression test

Every bug fix is covered by a test that fails without the fix.

## Refactors preserve output

A refactor shouldn't change what the code produces. Update tests that pin output only when an output change is intended.

## Parameterized tests

If a `@Test(arguments:)` test fails to compile because the argument type isn't `Sendable` or `Hashable`, add those conformances to the type, matching its siblings. Don't weaken the test.

```swift
enum Edge: CaseIterable, Hashable, Sendable {
    case top, leading, bottom, trailing
}

@Test(arguments: Edge.allCases)
func insetIsSymmetric(edge: Edge) { ... }
```

## Test targets

- Add new suites to the existing unit-test target for the module under test. Create a separate target only for a different kind of test, such as end-to-end tests.
- Name test targets after what they test, not after the fixtures they use.
- Name fixture types descriptively and generally (`SampleDocument`), not after the test that first needed them.
- Don't add explanatory comments to tests unless they carry information the test itself doesn't.
- Inline helpers that are used by a single test.
