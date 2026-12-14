---
description: "Conventions for the contents of .swift files — API design, naming, types, protocols, concurrency, doc comments, tests, formatting, and Package.swift. Use when writing, reviewing, or editing Swift code."
name: swift-conventions
---
This guidance describes how Swift code should be designed and written. Where it differs from general Swift habits or from patterns common in training data, follow this guidance.

Consult the topic references that apply to the code you are touching.

# References
- `references/api-surface.md`: Use when adding public or internal API — initializers, methods, parameters, protocol requirements, modifiers. Covers keeping the surface minimal, not exposing fixed decisions as parameters, removing derivable parameters, collapsing overlapping requirements, and returning opaque `some Protocol` types from modifiers.
- `references/domain-modeling.md`: Use when deciding what types and modules should exist and where their boundaries fall. Covers drawing boundaries along domain concepts, why deduplication is not a goal in itself, keeping core values independent of output formats, and treating accumulating workarounds as a sign the model is missing information.
- `references/protocols-and-generics.md`: Use when writing or reviewing protocols, conformances, generic constraints, associated types, closures-as-behavior, or macros. Covers protocols with concrete conformers over closure-wrapping structs, customization points, refined protocols for optional capabilities, compile-time rejection of invalid combinations, and starting concrete before going generic.
- `references/environment.md`: Use when code reads or writes environment values, providers, or theme/configuration data in an environment-driven (SwiftUI-style) design. Covers reading contextual values from the environment instead of hard-coding or threading them, modeling absence with `Optional` and default providers, and keeping library defaults unopinionated.
- `references/types.md`: Use when choosing how to represent data — enums vs strings, value types, optionality, nesting, storage, and stored vs computed properties. Covers closed and open value sets, custom escape hatches, encoding structural distinctions in types, internal `Storage` enums, and `ExistentialAny`.
- `references/naming.md`: Use when naming any type, case, property, method, argument label, module, target, directory, or SPI group, and when renaming. Covers exact names, type names vs property names, avoiding overloaded terms, terms of art, Apple vocabulary, prefixes and suffixes, and renaming completely.
- `references/access-control-and-modules.md`: Use when choosing access levels, adding `@_spi`, or adding or splitting modules, targets, and products. Covers minimal access, designing SPI groups as domains, dependency direction, and re-exporting core modules.
- `references/file-organization.md`: Use when creating files or folders, moving code, or ordering declarations. Covers one type per file, folders that mirror the domain, conformances in extensions, declaration order, inlining trivial helpers, and reusing existing helpers.
- `references/documentation.md`: Use when writing or reviewing doc comments or code comments. Covers what belongs in a doc comment, what never does, Swift markup, and consistent coverage.
- `references/concurrency-and-safety.md`: Use when writing or reviewing locks, `Sendable` conformances, casts, preconditions, trace or observer hooks, comparisons, or optimizations. Covers `Mutex` over `NSLock`, narrow `@unchecked Sendable`, avoiding force casts on untrusted input, debug-only misuse warnings, tracing an operation once it's complete, and root-cause fixes.
- `references/testing.md`: Use when writing or reviewing tests with Swift Testing. Covers testing behavior rather than configured values, regression tests for fixes, preserving output during refactors, test target layout, and parameterized test arguments.
- `references/formatting-and-packages.md`: Use when formatting Swift code, writing availability attributes, or editing `Package.swift`. Covers line length, conditional compilation indentation, tools version, and dependency ordering.
