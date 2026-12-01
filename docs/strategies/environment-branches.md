# Environment branches: use with care

## Step-by-step walkthrough

<details>
<summary>Step 01 — Develop changes on the shared branch</summary>

![Step 01 of 05: Develop changes on the shared branch](../assets/strategy-steps/environment-branches/step-01.png)
</details>

<details>
<summary>Step 02 — Merge a snapshot into staging</summary>

![Step 02 of 05: Merge a snapshot into staging](../assets/strategy-steps/environment-branches/step-02.png)
</details>

<details>
<summary>Step 03 — Promote another snapshot to production</summary>

![Step 03 of 05: Promote another snapshot to production](../assets/strategy-steps/environment-branches/step-03.png)
</details>

<details>
<summary>Step 04 — Route hotfixes back through every branch</summary>

![Step 04 of 05: Route hotfixes back through every branch](../assets/strategy-steps/environment-branches/step-04.png)
</details>

<details>
<summary>Step 05 — Prefer building once and promoting the same artifact</summary>

![Step 05 of 05: Prefer building once and promoting the same artifact](../assets/strategy-steps/environment-branches/step-05.png)
</details>

An environment-branch workflow keeps a persistent branch for each deployment environment, such as `testing`, `staging`, and `production`, and merges changes from one branch to the next to promote them.

This is not the same as a release branch. A release branch represents a version or support line; an environment branch represents a deployment destination. Confusing the two creates unclear ownership and release history.

## Why teams consider it

- The branch names make an apparent progression visible.
- Teams may already use branches as triggers for deployment automation.
- Operators may want a reviewable reference to the code assigned to an environment.

## Costs and failure modes

- **Branch drift:** Environments diverge as fixes are applied in one branch but not another.
- **Unclear promotion:** Merging a branch does not guarantee that the exact tested build is what was deployed.
- **Reverse merges:** Fixes made in production must be propagated back through every lower environment and to the development branch.
- **Configuration confusion:** Environment-specific configuration may be committed into branches, causing accidental exposure or inconsistent behavior.
- **Hidden queueing:** A change can be "in staging" while later work is integrated elsewhere, making the final production content difficult to reason about.

## Prefer artifact promotion when possible

Build a versioned artifact once from an approved commit, test that artifact, and promote the same artifact through environments. Record commit, build, and deployment identifiers. Keep environment-specific configuration outside source branches and manage it through controlled configuration mechanisms.

## If environment branches are required

Document what commit or artifact each branch represents, define who can promote and how, make merge direction explicit, test the exact promoted content, keep environment configuration out of the branch where possible, and reconcile fixes back to the development line immediately. Review periodically whether the deployment system can replace the branch workflow.
