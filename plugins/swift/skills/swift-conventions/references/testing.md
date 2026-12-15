# Testing

Tests verify the behavior of the code, not the particular values it happens to be configured with. A small number of behavioral tests, plus an end-to-end test that exercises real output, catches more regressions than an exhaustive table of values.

## Test only behavior or interaction

Before writing a test, name the logic that could be wrong: a computation, a branch, or parts of the code that affect each other. If there is none, don't write the test. A declaration that someone chose freely, such as a constant, a category or a default, has no logic. A test of it only repeats the choice, so it fails when the choice changes on purpose and gives the code a second place to keep in sync.

```swift
// AVOID: Restates a declaration. Nothing computes the category, so the test
// can only fail when someone changes it on purpose.
@Test func exportIsAFileCommand() {
    #expect(Command.export.category == .file)
}
```

```swift
// PREFER: Tests how categories and the menu interact, with a command that
// the test declares itself.
@Test func menuListsOnlyTheCommandsInItsCategory() {
    let export = Command(name: "Export", category: .file)
    let undo = Command(name: "Undo", category: .edit)

    #expect(Menu(category: .file, commands: [export, undo]).items == [export])
}
```

When a test of real behavior depends on such a declaration, set it in the test instead of relying on the one in the code. If changing a declaration on purpose breaks a test, don't update the expected value to match. Remove the test, or rewrite it to test behavior.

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

Every bug fix is covered by a test that fails without the fix. The exception is a fix that only corrects a declared value, which has no behavior to test.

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
- Keep each kind of test in its own target. An end-to-end target holds only tests that check the output the code produces; a test that checks a Swift API directly, such as a resolved value or a decoded type, belongs in the unit-test target, even when it shares a suite with output tests. Split such a suite between the two targets. Kinds of test can then be run, skipped or configured separately, for example when only the end-to-end tests need a package trait.
- Name test targets after what they test, not after the fixtures they use.
- Name fixture types descriptively and generally (`SampleDocument`), not after the test that first needed them.
- Don't add explanatory comments to tests unless they carry information the test itself doesn't.
- Inline helpers that are used by a single test.
