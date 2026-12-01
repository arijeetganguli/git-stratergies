# Feature-branch workflow

## Step-by-step walkthrough

<details>
<summary>Step 01 — Start at the current integration branch</summary>

![Step 01 of 05: Start at the current integration branch](../assets/strategy-steps/feature-branching/step-01.png)
</details>

<details>
<summary>Step 02 — Work in a focused topic branch</summary>

![Step 02 of 05: Work in a focused topic branch](../assets/strategy-steps/feature-branching/step-02.png)
</details>

<details>
<summary>Step 03 — Sync with the base and test together</summary>

![Step 03 of 05: Sync with the base and test together](../assets/strategy-steps/feature-branching/step-03.png)
</details>

<details>
<summary>Step 04 — Request review and resolve feedback</summary>

![Step 04 of 05: Request review and resolve feedback](../assets/strategy-steps/feature-branching/step-04.png)
</details>

<details>
<summary>Step 05 — Merge promptly and delete the branch</summary>

![Step 05 of 05: Merge promptly and delete the branch](../assets/strategy-steps/feature-branching/step-05.png)
</details>

Feature branching means isolating a change on a branch before integrating it. It is a broad practice, not a complete release strategy: it does not prescribe branch lifetime, review policy, merge method, release cadence, or support for old versions.

## A healthy short-lived version

1. Create a focused branch from the current integration branch.
2. Keep the change narrow; integrate regularly and ask for review early.
3. Keep the branch current using the team's merge/rebase policy.
4. Pass required checks and merge promptly.
5. Delete the branch after integration.

This is the foundation of GitHub Flow and many trunk-based workflows.

## Long-lived feature branches

A branch that isolates work for weeks or months can be justified for research, compatibility prototypes, or work that cannot yet be integrated safely. It should be treated as an explicit exception with an owner, an integration plan, and a known expiry or decision point.

### Drawbacks and alternatives

- Long branches defer conflict discovery and accumulate changes that are difficult to review together.
- The code may become incompatible with trunk or dependent work may make different assumptions.
- Continuous integration on a branch does not validate how the eventual combined state behaves.
- Prefer incremental compatible changes, feature flags, parallel implementation behind an interface, or a time-boxed prototype when those approaches meet the need.

If work must remain isolated, merge or rebase from the integration branch regularly as policy permits, run integration checks, and maintain a clear path to discard or merge the experiment.
