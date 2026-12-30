# Working Across Packages

Use this when a stage changes a package that others depend on, or needs a change in one of its dependencies. Give each package its own workspace and agent, develop them side by side against each other's local checkouts, then land them in dependency order. Landing one side before trying the other leads to repeated rounds of changes.

An upstream change that is useful and can be judged by itself is still better as an earlier stage.

## Contents

- [Know what a pin protects](#know-what-a-pin-protects)
- [Update a pin when the package's code changes](#update-a-pin-when-the-packages-code-changes)
- [Develop against local checkouts](#develop-against-local-checkouts)
- [Land in dependency order](#land-in-dependency-order)
- [Add a package partway through](#add-a-package-partway-through)

## Know what a pin protects

Don't assume that an upstream change breaks downstream packages. A package with a committed `Package.resolved` keeps building against the version it pins until someone updates the pin. So don't hold back a breaking change, add a compatibility layer, or rush out downstream fixes to prevent a break that won't happen.

Check that the pin exists first. Without a committed `Package.resolved`, a version range or branch requirement can pick up the new code. A pin also protects only the package being built, because SwiftPM ignores the `Package.resolved` files of its dependencies.

## Update a pin when the package's code changes

Every downstream pull request changes that package's own code, and carries the pin update that the code needs. A pull request that changes only `Package.resolved` costs a workspace, a review and a CI run, and gains the package nothing that its next real change won't bring. Until then it keeps building against its old pin, which isn't unfinished work, so don't add a stage or a follow-up for it.

A package that needs the upstream result without changing its own code, such as a bug fix that it's waiting for, is the exception. There, the pin update is the change.

1. While planning, find the packages that pin the one you're changing, whether they depend on it directly or through another package. Look at how each uses what changes to see whether its code has to change, and build it against the local checkout if that doesn't settle it. Only those that do are part of the stage.
2. Once the user has approved the code in every repository, build and test each downstream package in the stage against the local checkout. Do this before opening any pull request, while the upstream design can still change.
3. Land the code change and the pin update together, with the stage. If the requirement in `Package.swift` excludes the new version, update that too. The new pin also brings in every upstream change since the old one, so check for effects that don't come from this stage.

If adapting a package is too big for this stage, add a later stage that updates its pin and adapts its code together. Show in the plan that the package is still on the old version.

## Develop against local checkouts

Point each downstream package that you build at the checkout in the upstream package's workspace:

```sh
# In the downstream package
swift package edit NetworkCore --path <path to NetworkCore in its own workspace>
```

This overrides the dependency throughout the package graph without changing `Package.swift`. It also has two side effects that you mustn't commit:

- The dependency's pin disappears from `Package.resolved`. If it was the only pin, the file is deleted.
- A `Packages/` directory appears, with a link to the local checkout.

Build against that checkout, but don't edit it from here. If the upstream package needs a change, its own agent makes it, so that the user can review it there.

Before preparing commits, run `swift package unedit NetworkCore` and check that `Package.resolved` is back to normal.

Xcode doesn't use this override. Add the local package to the Xcode workspace instead. If you have to use `.package(path:)` in `Package.swift`, don't commit it.

## Land in dependency order

Wait until the change in every repository has been signed off and has passed its checks, including CI's checks run locally. Then:

1. Push all the branches and open all the pull requests. In each downstream branch, temporarily point the dependency at the upstream branch so that CI can build it. Keep that pull request a draft.
2. Merge the package furthest upstream.
3. In the packages that depend on it, replace the temporary branch with the merged commit or new release, and update `Package.resolved`. Run the full checks only if the dependency's code differs from the local checkout that you already [checked against](../SKILL.md#check). Once nothing upstream of a package is still unmerged, take its pull request out of draft and tell the user that it's ready to merge.
4. Repeat downstream. Never merge a dependency on a temporary branch.

## Add a package partway through

A stage often turns out to need another package: the right fix is upstream, or only real downstream use can show whether an API works.

1. **Reconsider the stage.** Update its repositories, decisions and, if necessary, its purpose. Tell the user what you're adding and why. If the stage is now too big to review in one sitting, split it.
2. **Create a workspace for the package and start an agent in it.** Branch from the package's latest `main`, using the stage's branch name. If the name doesn't suit the new repository, choose one that suits them all and rename the branches you haven't pushed.
3. **Separate old breakage from new.** Upstream `main` may be well ahead of the downstream pin. If the checks fail once you run them, try the downstream package against an unmodified upstream `main` before blaming this stage's change.
4. **Put the code where it belongs.** Move code that was in the wrong package only because the right one wasn't in the stage. Remove workarounds, and revisit decisions made without the new package in view.

If pull requests are already open, return them to draft until the user has signed off on the new package's change and on anything it altered in the others, and the checks pass again. If the stage's pull request in a repository has already merged, don't open a second one there. Make the correction a new stage, and [change the plan](../SKILL.md#when-the-plan-no-longer-fits) to put it before the work that needs it.
