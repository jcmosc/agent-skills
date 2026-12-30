---
name: swift-coordination
description: "How to carry a Swift change from planning to merge, as one pull request, a sequence of stages, or a change across several Swift packages that depend on each other. Use when planning, splitting, starting, resuming or replanning a Swift change, when a change affects upstream or downstream packages or their Package.resolved pins, when naming branches or opening pull requests for such work, and whenever work uncovers a bug, inconsistency or dependency that wasn't planned for. Applies on top of whatever tool or skill manages workspaces and agents."
---
# Swift Coordination

Deliver a large change as small stages, landed in dependency order. Plan, execute, review, check and land each stage before settling the ones that depend on it.

Three ideas drive everything below:

- **Decide late.** Most rework comes from reversing decisions made with too little context. Make each decision in the stage that needs it, when the real code is in front of you.
- **Leave every codebase better than you found it.** Stages exist to make work easy to review, not to protect a fixed scope. Each stage leaves the code it touches consistent, with no known bug or workaround kept because its fix wasn't planned.
- **Design together, land separately.** Develop changes to several repositories side by side, but write each pull request as if it were the only one.

Use your environment's own tools and guidance to create workspaces and run agents. If the change fits in one stage, skip the plan and go to [Run a stage](#run-a-stage).

If a stage touches a package that other packages depend on, or needs a change in one of its dependencies, read [references/multiple-packages.md](references/multiple-packages.md) before planning it. A downstream package is part of the stage only if its own code has to change. Its pin is updated with that code, not on its own.

## Plan the stages

Describe the end state, then work backward to the stages that reach it. A stage has one purpose, passes the checks on its own, and can be reviewed in one sitting. It produces exactly one pull request in each repository it changes. If a repository needs two, the work is two stages.

To decide whether two pieces of work share a stage, ask whether either would end up worse if designed without the other. If so, keep them together, even across repositories. If not, separate them. When work that belongs together is too big to review, find a smaller part of the design that can land first.

For each stage, record its number, name, purpose, dependencies, repositories, status (queued, active, paused or merged) and the decisions it will make. Write those decisions as open questions. Answer one early only if the split or order of the stages depends on it.

```markdown
<!-- AVOID: Settles the design before the code it depends on exists. -->
3. Response caching. Add an `actor ResponseCache` with an LRU policy and a 50 MB limit.
```

```markdown
<!-- PREFER: Says what the stage is for and what it will decide. -->
3. Response caching. Repeated requests don't reach the network.
   Depends on 2. Touches NetworkCore. Queued.
   Decides: where the cache sits, what evicts an entry, who sets the limit.
```

Show the user the plan before starting the first stage.

### Keep context with its stage

Keep the plan in the coordinating workspace, with a context directory for each stage. Leave both uncommitted, and keep them after the stage's own workspace is gone, because later stages may need them.

Record a stage's decisions, reasons and open questions in its context directory, not in the plan. An agent should be able to pick up a stage from the plan, that directory and the principles passed on by earlier stages.

Pass on principles, not just results. "`Request` stores its headers in an array" ties a later stage's hands. "Preserve the order and duplicates of whatever the caller provides" lets it choose well.

Write every rule about the code in the plan or a stage's documents, whether a principle, a decision or a limit on the stage, as the outcome the code should have, not as changes that are allowed or forbidden. Which changes are allowed then follows from the rule, including ones nobody foresaw. "No new SPI on the core's internals" forbids one change and says nothing about the next. "Each SPI group is a bounded context in its clients' terms, not a way to reach internals" describes the result, and what may and may not be added follows from it.

Limits on a stage's scope are rules too. "Stage 4 may change the output of retried requests only" rules out whatever else the fix reaches, though it serves the same goal. "Output changes only where it moves closer to the reference behavior, with a test for each" lets the stage take the fix wherever it leads. When a recorded rule names changes rather than an outcome, work out the outcome behind it. A change that serves that outcome isn't a departure: make it, and tell the user.

Clear every rule of your own with the user before you write it in the plan or a stage's documents. Later agents take what's written there as the user's decision, so a rule that the user never saw ends up shaping the code as if they had asked for it.

### Give every repository's change its own workspace and agent

Each repository that a stage changes gets its own workspace, with its own agent running in it. This includes a small upstream fix, a small downstream adaptation, and a change split off along the way. Never create a workspace without an agent, and never edit one workspace from another. The user reviews each change by opening its workspace and talking to the agent that made it, so a workspace with nobody in it can't be reviewed.

If your environment supports nested workspaces, nest them to match the work, so that the user can find each change under the stage it belongs to:

```
coordinator
├── request-building            stage in one repository
└── response-decoding           stage across repositories
    ├── NetworkCore
    └── NetworkClient
```

A change split off along the way is a stage of its own, so nest it under the coordinator, not under the stage that uncovered it.

Hold each conversation where the work is:

- **In a repository's workspace:** everything about the change to that repository, including its design questions, progress, review, sign-off and check results.
- **In the stage's workspace, when the stage spans repositories:** only what concerns them together, such as a design that crosses packages and the order of landing. This agent coordinates the others and doesn't make their changes. A stage in one repository needs only that repository's workspace.
- **In the coordinating workspace:** only the overall plan and changes to it.

Don't relay questions, feedback or approvals from one workspace's conversation to another. The user can open each one, and relaying loses the code and context they need to decide. If a stage shows that the plan should change, discuss that change in the coordinating workspace, and leave design questions where they arose.

### Brief agents only with what the user has said

A brief contains what the user asked for and where to find the documents they can review, and nothing of your own. Don't embellish it, extrapolate from it, or add context, information or rules. The user doesn't see the brief, so they can't review or approve what you add, and the agent takes every line of it as coming from them.

If you think an agent can't do its job without something the user hasn't said, tell the user before briefing it. Once they agree, it goes in `AGENTS.md` or somewhere else they can audit, not in the brief.

## Run a stage

### Start

Wait until every stage this one depends on has merged. Run stages in parallel only if they're independent: stages that shape the same API or rewrite the same code aren't.

Create the stage's workspaces now, not while it's queued, and start an agent in each. Branch from the latest `main` in every repository, with the same branch name.

### Plan

Read the code as it is now and check that the stage's purpose still makes sense. State the problem in each repository's own terms: what happens, what should happen, and how to see the difference.

Then make the stage's decisions and record them. Bring public API design, and anything else the user would want to choose, to them as options with a recommendation. Decide the rest yourself, but [clear each decision with the user](#keep-context-with-its-stage) before recording it. If there's one natural solution, say so instead of inventing alternatives. A problem that the related packages already solve one way has one natural solution: follow that pattern, such as how another setting is read or another type conforms, and mention it, rather than offering options.

### Design one problem at a time

A stage usually holds several design problems, and some build on others: the decisions of one become constraints that the next is designed within. Before writing code, list these problems in order and confirm the list with the user. Then design the foundational one alone, and start on a problem that builds on it only once it has settled. Show the foundation through its simplest direct use, such as one case built and used by hand, not through the parts that will build on it.

Split the work by design problem, not by what could land separately. While a problem is being designed, its code doesn't need to compile, pass tests or handle every case. It only needs to make that problem's decisions reviewable. Requirements, features and edge cases that belong to a later problem wait for it, even though the stage can't finish without them. Solved early, they pull the foundation toward their needs and bury its design among secondary concerns. Revisit the foundation only when a later problem shows that it can't be built on.

Suppose a stage adds caching to a networking layer. How a response is identified and stored is the foundation. Eviction, invalidation and persistence each build on that. Designing them alongside it mixes four sets of decisions into one diff, and none of them can be judged on its own.

### Execute

Get the code in front of the user quickly. Builds, tests and linters are slow, and running them on a design that the user then changes is wasted work, so leave them until the code is approved. Before then, run something only to answer a question that shapes the design, such as reproducing a bug.

1. Write the smallest tests that show the problem. If the change can't be tested, say how you'll verify it.
2. Make the simplest change that solves the problem properly and leaves the surrounding design consistent. A smaller diff that adds a special case isn't simpler.
3. Rebase whenever `main` moves. Keep the intent of both sides in a conflict, and confirm that the problem still exists and your solution still fits. If you've already run the checks, [run them again if the code changed](#check).
4. Before review, reread the code you touched. Fix anything the change made inconsistent or redundant.

When the work contradicts a decision, change the decision and record why. Nothing is final until it merges, and a later stage can still revise it after that.

### Review

Stop as soon as the code is written, before running the checks or pushing anything. In each repository's workspace, its agent shows the user the diff, decisions, and a draft title and description for the pull request, and says plainly that the code hasn't been checked yet. The same agent folds each fix they ask for into the commit it belongs to, and shows the result without running the checks in between.

When the user approves the code, record their sign-off in the stage's context directory.

### Check

Run the checks after sign-off and before creating the pull request, so that CI confirms the result instead of discovering problems:

1. Confirm that the new tests fail without the change, for the right reason, and pass with it.
2. Run the repository's full checks, including everything CI runs. Read the CI configuration and run the same commands locally. Tell the user about any that can't run locally, such as a job for another platform.
3. Fold fixes into the commits they belong to, and rerun the checks they affect.

A result belongs to the code that was checked, not to its commit. Run the full checks again only when something that gets built or tested has changed: this repository's code, the code of a dependency, or the build configuration. The same code under another commit doesn't need them, such as after an amend, a squash merge, or a pin moved from a local checkout to the merged commit. Neither does a change to comments or documentation. To find out whether two commits hold the same code, compare them with `git diff` rather than running the checks.

If a fix changes the design or behavior that the user approved, show them that change and get their sign-off again. Fix a typo, formatting or a compile error without asking. Once the checks pass, record that beside the sign-off, so that the stage's other agents know when it's ready to land.

### Land

Push and open the pull requests only after the change in every repository has been signed off and has passed its checks. This doesn't need a second approval. The stage has merged when all of them have.

Tell the user that a branch or pull request is ready to merge only when they could merge it right now. While any upstream change in the stage is still unmerged, a downstream one isn't ready, even if it's finished, signed off and passing CI. Say what it's waiting for instead.

Then, before starting another stage, record the principles that later stages need, move lasting knowledge into the project's documentation, and check whether the plan still fits.

## Keep each pull request isolated

Write every branch name, commit and pull request as a single, self-contained change to its own repository. A reviewer who has never heard of the plan should find nothing missing and no sign that a plan exists.

- **Name branches after the change.** Use `streaming-response-decoding`, not `networking-rewrite/03-decoding`. Choose a name that makes sense in every repository the stage touches.
- **Describe only this change, and why this repository benefits.** Leave out the plan, the larger goal, other repositories, related pull requests and next steps. A dependency update can name the dependency and its version.
- **Find a local reason.** Replace "needed for the new client" with the limitation in this repository that the change removes. Give the user the wider context in conversation.

## Adapt as you learn

### When you find something unplanned

Fix it properly. Don't work around it, and don't leave it alone to keep the scope still. The only question is where the fix goes:

- **In this stage**, if the result would be worse without it, or if it's a small improvement to code you're already changing. Use a separate commit where you can. If the fix belongs in another package, [add that package to the stage](references/multiple-packages.md#add-a-package-partway-through).
- **In a separate change**, if it's unrelated or would make the stage too big to review. Give it its own workspace, agent and branch from `main`, and run it like any other stage. Always add it to the plan as a stage and renumber, even if it's small and you start it straight away, so that the plan accounts for every workspace and nothing gets forgotten. If it's large enough to need a plan of its own, ask the user what to do with it instead.

Pause the current stage only if it needs the separate change to merge first. Ask the user before fixing something that changes behavior others rely on, or that costs far more than it's worth.

### When the plan no longer fits

Change the plan as soon as a stage turns out to be wrong, missing or unnecessary. Look for an existing stage to widen before adding a new one. Because a stage can span repositories, a small in-between stage that only serves its neighbor is rarely needed.

Rewrite the plan as if it had been this way from the start. Renumber every stage in order, with no gaps and no suffixes such as 12a and 12b, and update the references between them. Outside the plan, refer to stages by name, so that renumbering changes nothing else.

Tell the user what changed and why. If an active stage has a new purpose or now depends on unmerged work, pause it until they've seen the new plan.

### When you pause a stage

Commit the work in progress locally. In the stage's context directory, record where you stopped, what you're waiting for and what comes next. On resuming, rebase, rerun any checks you had already run [if the code changed](#check), and confirm that the stage's purpose and decisions still make sense.
