# Parallel Feature Streams (PFS)

## Step-by-step walkthrough

<details>
<summary>Step 01 — Start feature A from main</summary>

![Step 01 of 06: Start feature A from main](../assets/strategy-steps/parallel-feature-streams/step-01.png)
</details>

<details>
<summary>Step 02 — Develop A on its own branch</summary>

![Step 02 of 06: Develop A on its own branch](../assets/strategy-steps/parallel-feature-streams/step-02.png)
</details>

<details>
<summary>Step 03 — Stack dependent feature B on A</summary>

![Step 03 of 06: Stack dependent feature B on A](../assets/strategy-steps/parallel-feature-streams/step-03.png)
</details>

<details>
<summary>Step 04 — A fails testing; hold B and keep both changes out of main</summary>

![Step 04 of 06: A fails testing; hold B and keep both changes out of main](../assets/strategy-steps/parallel-feature-streams/step-04.png)
</details>

<details>
<summary>Step 05 — Rework A and merge only after checks pass</summary>

![Step 05 of 06: Rework A and merge only after checks pass](../assets/strategy-steps/parallel-feature-streams/step-05.png)
</details>

<details>
<summary>Step 06 — Rebase B onto updated main and release independently</summary>

![Step 06 of 06: Rebase B onto updated main and release independently](../assets/strategy-steps/parallel-feature-streams/step-06.png)
</details>

**Parallel Feature Streams** is a practical, additive workflow for teams developing several substantial features at once when those features may be enabled or released at different times. It keeps isolation and conflict resolution at the developer/feature-branch level rather than turning release or environment branches into integration queues.

PFS is a descriptive name for this handbook's pattern, not a claim that it is a standardized industry methodology. It combines long-running feature branches, frequent developer-side synchronization, dependency-aware review, and feature flags with a protected shared `main`.

## Core shape

- **`main`:** The only shared integration branch. Keep it green and releasable.
- **Feature streams:** `feature/<issue>-<short-name>` branches, each with a named owner, purpose, test plan, dependency list, and next review date.
- **Dependent streams:** A downstream feature may be stacked on its prerequisite branch while the prerequisite is unmerged. Track that dependency explicitly and retarget/rebase the downstream branch when its prerequisite lands.
- **Feature flags:** Merge code before user exposure only when the disabled state is safe and tested. A flag controls rollout; it does not replace authorization or validation.
- **Flag ownership:** Give each temporary flag an owner, test both enabled and disabled states, and agree on its removal milestone.
- **Release selection:** Release from a known-good `main` commit and enable only the features that have passed their release gates. Unready features remain disabled or unmerged.

Do not use a permanent `develop`, release, staging, or production branch as a place to collect unrelated feature work. A short-lived release branch can still be used for a genuine stabilization/support need, but it is not the normal conflict-resolution layer in PFS.

## Golden flow

The golden flow is the normal path from starting a feature to releasing it. First classify the work as dependent or independent; most feature streams should be independent.

1. Define the feature owner, acceptance tests, dependencies, and release gate.
2. Start a private branch from the latest `main`. Branch from a prerequisite only when the feature cannot compile or be meaningfully tested without it.
3. Implement small, testable slices. Keep incomplete functionality disabled behind a safe, tested feature flag when it needs to merge before release.
4. Synchronize frequently with `main` (or the prerequisite branch for dependent work). Resolve conflicts and run integration checks on the developer-owned branch.
5. Open a focused review and merge to `main` after required checks pass. Do not use release or environment branches as an integration queue.
6. Merge dependent work in dependency order; independent work can merge as soon as it is ready, provided compatibility checks pass.
7. Release management selects approved features from an exact, green `main` commit, records the enabled flags, and promotes the same build artifact.
8. After release, observe the rollout, decide whether to expand or roll back feature exposure, and record the outcome.
9. Retire completed branches and remove temporary flags after rollout and cleanup checks pass.

The numbered diagram above illustrates the dependent A-to-B path. The independent parallel path is described below.

## Developer day to day

### Start and describe the stream

1. Create an independent feature branch from the latest `main`. For dependent work, record the prerequisite and base the downstream branch on that prerequisite.
2. Keep commits small, give the branch one owner, record its issue/feature flag, and publish its acceptance tests.
3. If the branch will be long-running, agree on its scope and checkpoints before it diverges. Split independent components into smaller mergeable changes where possible.

### Synchronize independent streams at the development level

Fetch and update a **private** feature branch regularly, ideally daily:

```sh
git fetch origin
git switch feature/ABC-123
git rebase origin/main
```

Rebase keeps a private branch linear, but rewrites its commits. If others share the branch, coordinate before rebasing; otherwise merge the latest `main` into that shared, independent feature branch:

```sh
git merge origin/main
```

Resolve conflicts on the feature branch, with the owners of the touched code, then run its unit, integration, and dependency tests. Do not pass an unresolved integration problem to a release or environment branch.

For a dependent branch B whose prerequisite A is not merged yet, update B against A rather than rebasing B onto `main`; otherwise B loses the prerequisite changes it needs to build and test.

### Dependent features

Represent dependencies as a directed list (A must land before B), not as a web of informal branch merges:

1. Branch A from `main`.
2. Branch B from A only when B cannot compile or be meaningfully tested without A.
3. Review B against A while A is under review; keep the dependency visible in the pull/merge request.
4. Merge A first. After A lands, retarget B to `main` and verify that the diff contains only B's work.
5. If A was merged with its commits preserved, rebase B onto `origin/main`. If A was squash-merged, replay only B's commits from the recorded A tip:

   ```sh
   git fetch origin
   git rebase --onto origin/main feature/ABC-100 feature/ABC-200
   git log --oneline origin/main..feature/ABC-200
   ```

   Here `feature/ABC-100` is the old A tip and `feature/ABC-200` is B. Verify the resulting diff before pushing. Preserve the old A tip until dependent branches are retargeted; coordinate first if B is shared.

Avoid merging B back into A, then A into B, or otherwise creating cross-branch cycles. If the dependency is only a runtime dependency, prefer a stable interface or disabled feature flag so both changes can integrate independently.

### Non-dependent parallel features

When features A and B can each compile, test, and be reviewed without the other's unmerged code, treat them as independent streams:

1. Branch both A and B from the latest `main`; do not stack B on A just because they are being developed at the same time.
2. Give each stream its own owner, tests, review, and release gate. Keep shared API and data-contract changes backward-compatible so either feature can land first.
3. Developers keep each open branch current with `main` and resolve any overlap in their own branch. Coordinate ownership for shared files and test the combined behavior before merging.
4. Merge each feature to `main` as soon as its checks pass. Use separate flags or release criteria when the features need different rollout dates; never gather them on a release or environment branch.
5. If B later proves to require A's code, make that dependency explicit and convert B to a stack on A rather than hiding the dependency in merge order.

Independent streams can be integrated in either order and rolled out separately. This avoids dependent-branch retargeting and reduces coordination, while still requiring regular synchronization to keep conflicts small.

### Respond to failed tests and roll back a feature

| Where the failure is found | Developer action |
|---|---|
| Before the feature branch is merged | Stop the merge, keep its flag off, fix the branch, or close it. If private commits must be discarded, reset only that private branch to its last known-good commit. |
| On `main`, with the feature disabled | Keep the flag off, repair the branch or submit a revert PR if the code still breaks builds/tests when disabled. Do not reset shared `main`. |
| In a release candidate or after rollout | Disable the feature flag first when safe, halt promotion, and provide a tested revert or fix-forward commit. Rebuild and verify from a new commit; do not move a published release tag. |

Use reset only for local/private history you are willing to rewrite:

- `git reset --soft <known-good>` moves the branch pointer and leaves changes staged.
- `git reset --mixed <known-good>` moves the pointer and leaves changes in the working tree, unstaged.
- `git reset --hard <known-good>` also discards tracked working-tree changes; use only after verifying the branch is private and the discarded work is backed up or unwanted.

For already shared or released history, prefer a new `git revert` commit (or the hosting provider's revert action) and regression tests. Reverting a merge commit requires choosing the mainline parent; follow the repository's merge policy rather than guessing.

## Release manager day to day

1. Review the feature board: owner, status, dependency order, branch health, required checks, flag state, and target release.
2. Keep release scope in a manifest or release notes: source `main` SHA, artifact/build ID, included feature flags, migrations, and rollback owner.
3. Select only tested and approved features for the release. Code already merged behind a safe, disabled flag can remain off; unmerged work is naturally excluded.
4. Build once from the selected `main` commit and promote that artifact. Avoid rebuilding different contents on staging/production branches.
5. If a candidate fails, stop promotion, turn off the faulty feature where safe, and ask the owning developer to fix or revert on a development branch. Do not cherry-pick a "good-looking" subset onto a release/environment branch.
6. Publish from an immutable tag/commit, record the flag state, and confirm the rollback/fix-forward path.

The release manager coordinates readiness and scope; developers resolve code conflicts before changes reach `main`. The release manager should not be routinely hand-merging parallel feature branches or resolving their conflicts on release/environment branches.

## What happens after release

A successful release is a rollout state, not a reason to stop ownership of the feature. PFS remains traceable after publication by keeping the release artifact, source commit, enabled flags, and rollout decisions connected.

1. **Confirm deployment.** Verify that the intended artifact is running in each environment and that the deployment matches the recorded `main` commit and build ID.
2. **Start with limited exposure.** Where operationally appropriate, enable flags for a small cohort or segment first. Keep the flag default off until the initial checks pass.
3. **Observe the feature and its dependencies.** Monitor the feature owner’s error rate, latency, resource use, business metrics, and relevant migration or compatibility signals.
4. **Keep the rollback path ready.** Define whether a feature is disabled first, whether the whole deployment is restored, or whether a fix-forward commit is required. Do not wait for an incident to decide.
5. **Expand or stop the rollout.** Promote exposure according to predefined success criteria. Disable or halt the rollout if the signals fail, even if the underlying code remains deployable.
6. **Resolve the next change on a current development line.** Fixes for current development go through a normal feature branch and `main`. Changes to an already released line follow the supported-release backport policy.
7. **Clean up the branch and temporary flag.** Remove the feature branch after dependent branches are retargeted and the feature no longer needs isolation. Remove temporary flags after rollout is stable and no fallback compatibility need remains.
8. **Record the outcome.** Preserve release notes, metrics, incidents, follow-up work, owners, and the date the flag or branch was removed.

The owner remains responsible for the stream through rollout and cleanup. The release manager owns the release record and promotion decision; developers own code investigation and fixes; operations or the on-call owner owns runtime recovery. These roles may overlap in a small team, but the responsibilities should not be implicit.

### Recovery choices after rollout

| Situation | First choice | Git and release response |
|---|---|---|
| The feature is faulty but disabling it is safe | Disable the flag | Stop rollout; keep the artifact and tag unchanged; fix or revert on a normal development branch and validate before re-enable |
| The deployment broke shared infrastructure or compatibility | Roll back or disable affected features | Restore the last known-good immutable artifact; disable configurations/flags if that is faster and safer |
| The feature is being observed but metrics are inconclusive | Hold the rollout | Preserve the current exposure, continue observation against agreed criteria, and communicate the decision |
| A small correction is safe to deploy | Fix forward | Create a reviewed, tested commit; build and promote a new immutable artifact; do not rewrite or retarget the published tag |
| A supported older release needs the correction | Backport the fix | Patch the appropriate maintenance/release line, test that line, and merge or port an equivalent correction to `main` |

Feature flags should be temporary. Retain permanent flags only for explicit, reviewed operational or subscription policies, and document their owners and semantics. Do not keep a successful temporary flag indefinitely as an informal branch or rollback mechanism.

### Minimum post-release evidence

Keep a small, reusable release record containing:

- Source `main` commit and immutable artifact/build ID
- Included and excluded features
- Final flag names, owners, and enabled segments
- Required checks and approvals
- Deployment and rollout timestamps
- Observed health and release-decision metrics
- Rollback/fix-forward owner and actions taken
- Known follow-up defects and flag/branch cleanup dates

Use this evidence to decide both individual feature exposure and whether the PFS process itself needs adjustment.

## Keep conflicts manageable

- Sync actively maintained branches with `main` on a regular cadence; small frequent rebases/merges are cheaper than a late integration week.
- Assign clear ownership to shared files and interfaces; coordinate incompatible schema/API changes before parallel implementation.
- Keep pull requests reviewable and run integration checks against the current `main`.
- Use a dependency stack only for genuine dependencies; otherwise branch independent work from `main`.
- Prefer merges/rebases over cherry-picking for normal integration. Reserve cherry-picking for exceptional backports to a separately supported maintenance line, and record the source commit.
- Use squash merges for independent features when a compact, easily revertible history is valuable. For stacked branches, either preserve ancestry with merge commits or retarget/rebase each dependent branch after its parent is squash-merged.
- A feature flag prevents premature exposure, not Git conflicts. Design for independently mergeable, backward-compatible changes.

## Mixing PFS with other workflows

- **Trunk-based development / GitHub Flow:** Best fit for the integration end of PFS. PFS adds explicitly owned, longer-lived feature streams; keep the merge path back to `main` short and controlled.
- **Release train:** Pair naturally with PFS. The train chooses what to enable and ship from `main`; it does not need a branch containing a hand-picked mix of commits.
- **Release branches:** Add only for stabilization or independently supported versions. Keep feature integration on `main`; apply reviewed maintenance fixes through the established backport policy.
- **Gitflow:** Possible, but usually redundant. Its `develop` and release branches add another integration layer; use it only if the release/stabilization constraints justify that additional merge graph.
- **Fork-based contribution:** Use forks for the permission boundary, then apply PFS only to trusted internal feature work if needed.

## Costs and when not to use it

PFS trades isolation for branch maintenance. Long-lived branches can still diverge; dependency stacks require careful rebasing after squash merges; feature flags add testing combinations and cleanup work; and reviewers must track more simultaneous work. It is a poor fit when developers cannot synchronize frequently, features cannot be made safe while disabled, or the team lacks clear ownership for integration conflicts. In those cases, prefer smaller slices on trunk, a simpler short-lived feature-branch workflow, or a deliberately scheduled release branch for the specific stabilization requirement.
