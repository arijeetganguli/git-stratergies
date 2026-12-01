# Release branches

![Animated branching diagram: a release branch is cut for stabilization and fixes are merged back to main](../assets/animations/release-branches.gif)

<details>
<summary>Pause and inspect the animation step by step</summary>

GitHub autoplays the GIF above without playback controls. Expand a checkpoint below to hold that stage on screen.

<details>
<summary>Step 1: Continue normal work on main</summary>

![Checkpoint 1: Continue normal work on main](../assets/animation-steps/release-branches/step-1.png)
</details>

<details>
<summary>Step 2: Cut a branch from the release point</summary>

![Checkpoint 2: Cut a branch from the release point](../assets/animation-steps/release-branches/step-2.png)
</details>

<details>
<summary>Step 3: Stabilize and accept scoped fixes</summary>

![Checkpoint 3: Stabilize and accept scoped fixes](../assets/animation-steps/release-branches/step-3.png)
</details>

<details>
<summary>Step 4: Send each fix back to main</summary>

![Checkpoint 4: Send each fix back to main](../assets/animation-steps/release-branches/step-4.png)
</details>

<details>
<summary>Step 5: Tag the release and retire the branch when support ends</summary>

![Checkpoint 5: Tag the release and retire the branch when support ends](../assets/animation-steps/release-branches/step-5.png)
</details>
</details>

A release branch separates work for a specific release or supported version from ongoing development. It is commonly paired with trunk-based development or GitHub Flow: normal work integrates on `main`, and a branch is created only when the release needs an independent stabilization or maintenance path.

## Typical workflow

1. Keep normal development on `main`.
2. At a defined release point, create a branch from the exact candidate commit (for example, `release/3.4`).
3. Permit only release-relevant fixes on that branch; require the usual review and checks.
4. Tag the final release commit and record the artifact/build identifier.
5. Apply each release fix to `main` as well, normally by merging the change or applying an equivalent reviewed commit.
6. Retire the branch when its support window ends.

For several active product versions, create a separate branch per supported line and publish ownership, end dates, and backport rules.

## Fits well when

- The release needs a bounded stabilization period.
- Customers run multiple versions that still receive security or maintenance fixes.
- A certification or platform gate applies to a particular release line.

## Drawbacks and alternatives

- **Compared with one trunk and tags:** A release branch permits independent fixes but creates divergence and ongoing maintenance. If deployed releases do not need further changes, a tag may be enough.
- **Compared with Gitflow:** Release branches add only the isolation required by release work and avoid a mandatory `develop` branch. They require the team to define release ownership and merge-back explicitly.
- **Compared with long-lived feature branches:** Release branches isolate a published version with a concrete support reason; feature branches isolate unfinished work and usually increase integration risk as they age.

## Backport policy

For every fix, identify the affected versions, choose the oldest applicable supported branch, and record which branches received the fix. Prefer merging where ancestry and policy make it clear; use cherry-picking when necessary, and link the original and copied commits in the change record. Test each target line. Do not assume one branch's passing checks prove another branch is correct.

## Lifecycle controls

- Publish the support matrix and branch end-of-life dates.
- Protect release branches and restrict who can change release metadata.
- Require security fixes to follow the same traceable review and test path.
- Audit stale branches and retire those with no supported consumers.
- Keep release branch names and tags unambiguous and consistent.
