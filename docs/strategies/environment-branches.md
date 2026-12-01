# Environment branches: use with care

![Animated caution diagram: environment branch promotions can drift and require reverse merges; promote the same artifact instead](../assets/animations/environment-branches.gif)

<details>
<summary>Pause and inspect the animation step by step</summary>

GitHub autoplays the GIF above without playback controls. Expand a checkpoint below to hold that stage on screen.

<details>
<summary>Step 1: Develop changes on the shared branch</summary>

![Checkpoint 1: Develop changes on the shared branch](../assets/animation-steps/environment-branches/step-1.png)
</details>

<details>
<summary>Step 2: Merge a snapshot into staging</summary>

![Checkpoint 2: Merge a snapshot into staging](../assets/animation-steps/environment-branches/step-2.png)
</details>

<details>
<summary>Step 3: Promote another snapshot to production</summary>

![Checkpoint 3: Promote another snapshot to production](../assets/animation-steps/environment-branches/step-3.png)
</details>

<details>
<summary>Step 4: Route hotfixes back through every branch</summary>

![Checkpoint 4: Route hotfixes back through every branch](../assets/animation-steps/environment-branches/step-4.png)
</details>

<details>
<summary>Step 5: Prefer building once and promoting the same artifact</summary>

![Checkpoint 5: Prefer building once and promoting the same artifact](../assets/animation-steps/environment-branches/step-5.png)
</details>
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
