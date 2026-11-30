# Glossary

- **Backport:** Applying a fix from a newer development line to an older supported release line.
- **Branch:** A movable reference to a commit. A branch name does not itself enforce permissions or deployment behavior.
- **Cherry-pick:** Copying the change introduced by a commit onto another branch as a new commit. Useful selectively; repeated cherry-picking can lose ancestry context and create duplicate work.
- **Default branch / trunk:** The primary shared integration branch, often named `main`.
- **Deployment:** Installing a build into an environment. Deployment is not necessarily the same as making the feature available to users.
- **Feature flag:** A runtime control that changes whether functionality is enabled. Flags can enable incomplete code to be integrated safely, but require access controls, tests, and cleanup.
- **Fast-forward:** Moving a branch pointer forward without creating a merge commit when its history is already an ancestor of the new commit.
- **Hotfix:** A time-critical correction for a released product, still subject to the team's minimum safety and review controls.
- **Integration branch:** A shared branch where multiple contributions are combined and validated before release.
- **Merge commit:** A commit that joins histories from two or more parent commits.
- **Pull request / merge request:** A proposal to review and integrate changes. Naming depends on the hosting platform.
- **Release branch:** A branch used to stabilize or maintain a specific release line independently from ongoing development.
- **Revert:** A new commit that undoes the effect of an earlier commit while preserving shared history.
- **Tag:** A named reference, commonly used to identify a release commit. Prefer immutable, annotated release tags where supported.
- **Topic branch:** A short-lived branch for a focused change, often called a feature branch.
- **Trunk-based development:** A practice of integrating small changes into one primary branch frequently, using direct commits or very short-lived branches.
- **Working tree:** The checked-out files in a local repository.
