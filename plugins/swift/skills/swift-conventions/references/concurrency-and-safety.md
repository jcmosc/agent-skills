# Concurrency and Safety

The compiler's concurrency and type checks are evidence about whether the code is correct. Work with them instead of silencing them, and fix problems where they originate.

## Use Synchronization primitives

Prefer `Mutex` and `Atomic` from the Synchronization module to Foundation locks. Put the protected state inside the mutex rather than guarding a separate stored property.

```swift
// AVOID: Nothing ties the lock to the state it guards.
final class Registry: @unchecked Sendable {
    private let lock = NSLock()
    private var entries: [Key: Entry] = [:]
}
```

```swift
// PREFER
import Synchronization

final class Registry: Sendable {
    private let entries = Mutex<[Key: Entry]>([:])

    func entry(for key: Key) -> Entry? {
        entries.withLock { $0[key] }
    }
}
```

## Treat a concurrency error as a finding

If checked concurrency rejects a design, the design may be unsound. Investigate the error. Don't switch to an unchecked lock or `@unchecked Sendable` just to make it compile.

When a lock protects only bookkeeping and never the values it stores, scope `@unchecked Sendable` narrowly to those values rather than to the whole type.

```swift
struct UncheckedBox<Value>: @unchecked Sendable {
    let value: Value
}

final class Tracker: Sendable {
    private let pending = Mutex<[ID: UncheckedBox<Payload>]>([:])
}
```

Invoke user-supplied closures through the same synchronization that the rest of the codebase uses for user-supplied closures.

## Don't force-cast untrusted input

Public API never uses `as!` on values a caller supplies. Use a typed parameter or a failable initializer, or narrow the declaration's access.

```swift
// AVOID
public init(storage: AnyObject?) {
    self.element = storage as! Element
}
```

```swift
// PREFER
public init(element: Element) {
    self.element = element
}
```

For misuse that types can't prevent, emit a runtime warning in debug builds.

```swift
#if DEBUG
if configuration.isEmpty {
    print("warning: Gauge has an empty configuration and will draw nothing.")
}
#endif
```

Keep preconditions that guard invariants, and update tests to assert the intended behavior rather than removing the precondition.

## Trace an operation once it's complete

Call a trace, log or observer hook that describes an operation after the operation has made everything it describes, just before returning its result. A hook may inspect what was made, so one placed between the steps sees an incomplete state. The limit is a hook that reports the state before a change, such as a "will change" notification: that one goes before the change.

```swift
// AVOID: The trace runs before the node's children exist.
let (node, recorder) = makeNode(from: value)
recorder?.trace(node)
let children = makeChildren(of: node)
return children
```

```swift
// PREFER
let (node, recorder) = makeNode(from: value)
let children = makeChildren(of: node)
recorder?.trace(node)
return children
```

## Be correct for all inputs

- Implement the real comparison, not an approximation that only works for the inputs that exist today.
- Don't hard-code assumptions about configurable values.
- Never rely on dictionary or JSON object key order. Sort by an intrinsic property of the data, or store the order explicitly.
- Include what a file uses directly; don't rely on transitive imports.

## Optimize without side effects

- Don't add optimizer attributes such as `@inline(never)` without a concrete, demonstrated reason, and remove existing ones that lack one.
- Prefer optimizations with no observable side effects that keep method signatures and type layouts unchanged, even if the gain is smaller. Exploit existing invariants, such as sortedness, before changing behavior.
- Keep a batch operation semantically equivalent to its single-item version.
- When the system already has a mechanism for avoiding repeated work, such as a dependency graph that memoizes results, make that mechanism cover the slow case instead of adding a cache beside it in callers or tests. A second cache hides the mechanism's shortcoming from everyone else who pays for it, and it has to be kept consistent with the first.

## Fix the root cause

Fix bugs at their source, in the code you own. Don't patch dependencies, and don't paper over behavior with local overrides.
