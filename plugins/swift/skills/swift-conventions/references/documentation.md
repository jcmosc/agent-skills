# Doc Comments and Code Comments

A doc comment is written for the code that will use the symbol. It says what a caller needs to know and can't infer from the name and type. Everything else — how it works, why it was built this way, what it replaced — doesn't belong in a doc comment.

These rules also apply to code comments, and to the documents in a repository, such as its README, guides and design documents.

## What to document

- Document every public symbol, and every internal symbol that is used outside its own area of the codebase.
- Describe the symbol's behavior and any invariants or constraints a caller must respect.
- For a family of related APIs, explain when to use each one rather than the others.
- Keep coverage consistent within a type: if one case or member is documented, document its siblings to the same standard. When you document new API, bring the existing sibling API up to the same standard.
- When you deliberately defer something, leave a `TODO` in the code that says what is missing.
- When a hard-coded value was derived from a formula or ratio, document the derivation so it can be changed consistently.

## What never goes in a doc comment

```swift
// AVOID
/// A protocol for gauge styles. Unlike `ChartStyle`, gauge styles are
/// resolved lazily, which efficiently avoids redundant work. Each style is
/// either a fixed style or a style that follows the environment, which
/// resolves to its default when the environment has none. Conforming
/// types must implement `makeBody(configuration:)`. Logs a warning if
/// the configuration is empty.
///
/// - SeeAlso: `ChartStyle`
public protocol GaugeStyle { ... }
```

```swift
// PREFER
/// A type that applies a custom appearance to all gauges within a view
/// hierarchy.
public protocol GaugeStyle { ... }
```

The rejected version breaks most of these rules:

- **Restating the name, or what the type system already says.** "A protocol for gauge styles". "Either a fixed style or a style that follows the environment" is already visible in the type.
- **Restating language guarantees.** "Conforming types must implement…" is true of every protocol requirement.
- **Marketing.** "Efficiently" doesn't help anyone use the API.
- **Comparisons and padding.** "Unlike `ChartStyle`…" and `- SeeAlso` entries that add nothing.
- **Implementation and encoding details.** How the value is evaluated, how inputs are escaped, and which logs are emitted.
  This includes what takes effect when an optional setting or an override isn't set, such as a default or another
  setting it falls back to. Say what the setting controls, and leave its fallbacks to the code that applies them.
- **The requirements the code was written to meet.** A property or method's doc comment says what it is or controls,
  in the terms a caller uses to choose it. It doesn't restate the conditions its implementation satisfies, such as a
  threshold it meets, the other cases it covers, or how the state it describes comes about. "Whether a disabled row
  keeps its contrast", not "Whether a row that its disabled style dims stays opaque enough to keep its text readable,
  along with its children". Those conditions belong in the code and its tests.
- **Repeating a general mechanism.** Explain a mechanism once, where it is defined, not in every symbol that uses it.
  A type whose appearance comes from a style doesn't say so, or name the style that applies by default: that's true of
  every styled type, and it changes nothing about how a caller uses this one.
- **Rationale, narration, and history.** Why an approach was chosen, how the change was made, or what the task asked for.
- **Other projects.** Don't name other projects or their symbols, even when the code was ported from one. Don't point to
  another repository's documentation for the rest of a subject, or list how this project differs from it.

When a comment is redundant, delete it rather than rewording it.

## Prefer self-documenting code

If code is hard to follow, improve its naming or structure instead of adding a comment that repeats what the code already shows. Comment inside a function only where the code would otherwise surprise a new reader, and keep such comments to a single line where possible. Don't add doc comments to self-explanatory declarations, such as plainly named enum cases.

## Use Swift markup

Use `- Parameters:` and `- Returns:` for functions, but only include a field when it adds information beyond the summary.

```swift
/// Returns the value at a position along the curve.
///
/// - Parameters:
///   - progress: A position along the curve, where 0 is the start and 1
///     is the end. Values outside that range are extrapolated.
///   - total: The value the curve reaches at a progress of 1.
func value(at progress: Double, relativeTo total: Double) -> Double
```

When documenting a type that resembles one in SwiftUI, adopt the vocabulary Apple uses for the analogous type.

## Summarize a DocC page by what it is

Write the summary line of an article to match the kind of page. Describe what a reference page, such as an index or a module's landing page, contains. Use the imperative only for a page that teaches a task, where the reader does what the line says. An instruction at the top of a reference page reads as though the reader has something to do.

```markdown
<!-- AVOID: The page lists the events, so there is nothing to carry out. -->
# Event types

Find the events that each subsystem sends.
```

```markdown
<!-- PREFER: Says what the page contains. -->
# Event types

The events that each subsystem sends.
```

Describe the subject, not how the page arranges it or how its content was worked out. A fragment that names the content and then says how it's sorted or chosen, in the form "The <things>, <arranged> by <quality>", is a telltale of generated text. It's terse and quippy, it doesn't read naturally, and it describes how the writer produced the list rather than what a reader does with it. The headings already show the arrangement. When the subject needs an introduction, write it as technical prose: say what the subject is, in full sentences, as one engineer would explain it to another. The same goes for the whole article: it documents the API for the people who use it, so it doesn't explain the principle that decides where an entry goes, or how to add one. Guidance for whoever maintains the documentation belongs in the project's contributor documentation.

```markdown
<!-- AVOID: Says how the list is organized, which the headings already show. -->
# Shapes

The shapes of a drawing, grouped by how they're filled.
```

```markdown
<!-- PREFER: Says what a shape is. -->
# Shapes

A shape is a closed outline that a drawing fills or strokes, such as a rectangle or a path.
```

## Write sentences, not a noun with modifiers after a comma

Don't write a description in the form "<thing>, <modified>", where a noun phrase is followed by a comma and phrases that qualify it, such as "each with…", "at each of…", "grouped by…" or "which is…". The form is a telltale of generated text. It's terse and quippy, it doesn't read naturally, and it tends to describe how the writer produced the thing rather than what a reader does with it. Name the thing in a short summary, then give each further fact a full sentence with its own subject and verb. This applies to doc comments, articles, and text that users see, such as labels and messages. A qualifier that's needed to say which thing is meant belongs in the noun phrase, without a comma: "the declarations that are outside a rule". A comma is fine before examples that start with "such as", and between the clauses of a full sentence.

```swift
// AVOID: Two facts trail the noun, and "each" could refer to the fonts or the sizes.
/// Every font of a document, at each of the sizes it's used in, each with the page it first appears on.
func fonts(in document: Document) -> [(font: Font, page: Page)]
```

```swift
// PREFER
/// Returns the fonts that a document uses.
///
/// A font is returned once for each size it's used in. Every font is paired with the page it first appears on.
func fonts(in document: Document) -> [(font: Font, page: Page)]
```

## Style

- Write precise technical prose, as one engineer writing for another. Avoid both colloquialisms and terse, mechanical phrasing.
- Use only terms that the code or its domain defines. A term coined while designing or discussing a change means nothing to a reader who wasn't there. Say what it stands for with the names of the types and protocols involved: "conforms to the same protocols as `Content`", not "belongs to the same group as `Content`" when nothing defines such a group. If the concept needs a name of its own, define it in the code first.
- Define a term by what it is in its domain, not by what the documented module does with it. A theming module's article defines a component as a reusable element of a user interface, not as an element that a theme styles: the second is one use of the concept, and it leaves the reader without its meaning.
- Describe what a subject is and has, not what it lacks or which other symbol or page supplies the rest. "A popover's
  fill and placement", not "A popover's fill and placement. Its text color is the surface's." The reader looking up a
  subject needs its own contents, and an absence pointing elsewhere is a fact about the other subject, documented
  there. State an absence only when it's a constraint a caller must respect, such as a reference the type doesn't
  retain.
- Wrap comments to the line length by hand, because the formatter won't.
