---
name: swift-feedback
description: Turns the user's feedback on Swift code into a general rule that future agents follow. Use whenever the user corrects, questions, rewrites or approves a choice in Swift code (API design, naming, how concepts are factored, style, documentation, tests), even if they don't ask for it to be remembered, and whenever they ask to add, change or remove a Swift rule.
---

# Swift Feedback

Feedback on one piece of Swift code usually reflects a preference that applies to far more code. Act on the feedback, then record the preference in the skill that covers it, so that they don't have to give it twice.

## 1. Apply the feedback

Fix the code under discussion first. Look for the same problem elsewhere in the current change and fix it there too. Applying the feedback often shows where the rule stops holding.

## 2. Decide whether there is a rule

Record a rule when an agent working on different code, with no knowledge of this conversation, would do better for having read it.

Some feedback belongs elsewhere:

- **Bugs and one-off facts.** Fix them and record nothing.
- **Conventions of one project.** Put them in that project's `AGENTS.md` or `CLAUDE.md`.
- **Anything a formatter or linter can enforce.** Suggest the `swift-format` or SwiftLint setting. A tool applies it every time, and an agent may not.

Approval counts as feedback when the user picks one design over another or singles out a choice as right. Silence doesn't.

## 3. Find the principle

Record the reason behind the feedback, not the edit it led to. Ask what the user saw in the code that made it wrong, and what else would be wrong for the same reason.

For example, suppose the feedback is "`SessionManager` should just be `Session`". (This illustrates the method. Don't record it unless the user gives this feedback.)

- Too narrow: "Don't call types `SessionManager`." It never applies again.
- Too broad: "Use clear names." It changes no decision.
- About right: "Name a type for the thing it models, without a generic role suffix such as `Manager` or `Helper`. If no good name is left, the type probably combines several concepts."

Write a rule about code as the outcome the code should have, not as changes an agent may or may not make. Which changes are allowed should follow from the rule, including in cases it doesn't mention. "Don't add SPI for the core's internals" forbids one change and says nothing about the next. "Each SPI group is a bounded context in its clients' terms, not a way to reach internals" describes the result, and what may and may not be added follows from it.

Check a draft against two cases: one in unrelated code where it would change what an agent writes, and one where following it would be a mistake. If you can't find the first, the rule is too narrow or too vague. If the second is realistic, write it into the rule as a limit.

If the user didn't give a reason, infer one and tell them that you inferred it. Ask only when two plausible reasons would lead to different rules, and make the question a choice between those rules.

## 4. Find the repository

Make every edit in a local clone of `jcmosc/agent-skills`, or of the user's fork of it. The skills that hold the rules are in `plugins/swift/skills/`.

If you aren't already working in the clone, look for it among the user's other projects and check its `origin` remote. If you can't find it, ask the user where it is. Never edit the installed copy of the plugin, such as the one under `~/.claude/plugins/`, because the next update overwrites it.

## 5. Record it

Read the `description` of each skill in the folder and choose the one that an agent making this decision would load. If that skill keeps its rules in a `references/` folder, use the list in its `SKILL.md` to choose the file. If no skill fits, ask the user where the rule should go.

Read the whole file you're about to change, as it is in the clone now. The installed copy may be older, and another agent may have edited the clone. Search the other files and skills for rules on the same subject too. Then make the smallest change that captures the feedback:

- **An existing rule covers it.** The rule was missed or misread, so clarify its wording or add a better example. Don't add a second rule.
- **It narrows an existing rule.** Add the limit to that rule.
- **It contradicts an existing rule.** The newer feedback wins if it clearly applies to the same situation. Replace the old rule and tell the user what changed. If both could be right in different situations, ask where the line is.
- **It is new.** Add it to the file where an agent making that decision would look. Add a reference file only if no existing one fits. Whenever a reference file's scope changes, update its entry in `SKILL.md`, because agents use that entry to decide whether to read it.

Match the style of the file you're editing. If it has no clear style, write the rule like this:

````markdown
## <The rule, as a short heading>

<The outcome the code should have and why, in a few sentences. Include any limits.>

```swift
// AVOID: <What is wrong with it.>
<the shortest code that shows the problem>
```

```swift
// PREFER: <What is better about it.>
<the same code, following the rule>
```
````

The reason matters most, since it lets an agent handle cases the rule doesn't mention. Leave out the example when the rule is clear without one. Base examples on the code that prompted the feedback, but replace its names and details with generic ones. The repository is public, so never include the user's name, the project, the conversation or any of the project's code as it stands.

Leave the change uncommitted so that the user can review it. Commit or push only when they ask.

## 6. Tell the user

End your reply with the rule as you recorded it. Say which file it's in, and whether it is new, changed or a replacement. This is the user's chance to correct the generalisation. If they do, edit the rule in place.

Mention that the change is uncommitted, and that other agents get it only once it's pushed and the plugin is updated.

If you recorded nothing, say so only when the user might have expected a rule.
