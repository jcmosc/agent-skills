---
name: swift-coordination
description: "How to carry a Swift change from planning to merge, as one pull request, a sequence of stages, or a change across several Swift packages that depend on each other. Use when planning, splitting, starting, resuming or replanning a Swift change, when a change affects upstream or downstream packages or their Package.resolved pins, when naming branches or opening pull requests for such work, and whenever work uncovers a bug, inconsistency or dependency that wasn't planned for. Applies on top of whatever tool or skill manages workspaces and agents."
---
# Swift Coordination

Deliver a large change as small stages, landed in dependency order. Plan, execute, review and land each stage before settling the ones that depend on it.

Three ideas drive everything below:

- **Decide late.** Most rework comes from reversing decisions made with too little context. Make each decision in the stage that needs it, when the real code is in front of you.
- **Leave every codebase better than you found it.** Stages exist to make work easy to review, not to protect a fixed scope. Don't accept an inconsistent design, a known bug or a workaround because the fix wasn't planned.
- **Design together, land separately.** Develop changes to several repositories side by side, but write each pull request as if it were the only one.

Use your environment's own tools and guidance to create workspaces and run agents. If the change fits in one stage, skip the plan and go to [Run a stage](#run-a-stage).

If a stage touches a package that other packages depend on, or needs a change in one of its dependencies, read [references/multiple-packages.md](references/multiple-packages.md) before planning it. Updating the pins in downstream packages is part of that stage, not something to leave for later.

## Plan the stages

Describe the end state, then work backward to the stages that reach it. A stage has one purpose, passes the checks on its own, and can be reviewed in one sitting.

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

## Run a stage

### Start

Wait until every stage this one depends on has merged. Run stages in parallel only if they're independent: stages that shape the same API or rewrite the same code aren't.

Create the workspace, branches and agent now, not while the stage is queued. One workspace coordinates every repository in the stage. Branch from the latest `main` in each, with the same branch name.

### Plan

Read the code as it is now and check that the stage's purpose still makes sense. State the problem in each repository's own terms: what happens, what should happen, and how to see the difference.

Then make the stage's decisions and record them. Bring public API design, and anything else the user would want to choose, to them as options with a recommendation. Decide the rest yourself. If there's one natural solution, say so instead of inventing alternatives.

### Execute

1. Write the smallest tests that show the problem, and check that they fail for the right reason. If the change can't be tested, say how you'll verify it.
2. Make the simplest change that solves the problem properly and leaves the surrounding design consistent. A smaller diff that adds a special case isn't simpler.
3. Rebase whenever `main` moves. Keep the intent of both sides in a conflict, rerun the tests, and check that the problem still exists and your solution still fits.
4. Before review, reread the code you touched. Fix anything the change made inconsistent or redundant.

When the work contradicts a decision, change the decision and record why. Nothing is final until it merges, and a later stage can still revise it after that.

### Review

Stop before pushing anything. Once every repository is ready, show the user the whole stage: diffs, test results, decisions, and a draft title and description for each pull request. Fold each fix they ask for into the commit it belongs to.

### Land

Push and open the pull requests only after the user signs off on the whole stage. The stage has merged when all of them have.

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
- **In a separate change**, if it's unrelated or would make the stage too big to review. Give it its own branch from `main` and run it like any other stage. Start it now if it's small. Otherwise add it to the plan, because a note on its own gets forgotten.

Pause the current stage only if it needs the separate change to merge first. Ask the user before fixing something that changes behavior others rely on, or that costs far more than it's worth.

### When the plan no longer fits

Change the plan as soon as a stage turns out to be wrong, missing or unnecessary. Look for an existing stage to widen before adding a new one. Because a stage can span repositories, a small in-between stage that only serves its neighbor is rarely needed.

Rewrite the plan as if it had been this way from the start. Renumber every stage in order, with no gaps and no suffixes such as 12a and 12b, and update the references between them. Outside the plan, refer to stages by name, so that renumbering changes nothing else.

Tell the user what changed and why. If an active stage has a new purpose or now depends on unmerged work, pause it until they've seen the new plan.

### When you pause a stage

Commit the work in progress locally. In the stage's context directory, record where you stopped, what you're waiting for and what comes next. On resuming, rebase, rerun the tests, and check that the stage's purpose and decisions still make sense.
