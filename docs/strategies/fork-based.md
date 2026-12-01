# Fork-based contribution workflow

![Animated branching diagram: a contributor works in a fork and submits a pull request for maintainers to merge upstream](../assets/animations/fork-based.gif)

<details>
<summary>Pause and inspect the animation step by step</summary>

GitHub autoplays the GIF above without playback controls. Expand a checkpoint below to hold that stage on screen.

<details>
<summary>Step 1: Maintainer publishes the canonical project</summary>

![Checkpoint 1: Maintainer publishes the canonical project](../assets/animation-steps/fork-based/step-1.png)
</details>

<details>
<summary>Step 2: Contributor creates and syncs a fork</summary>

![Checkpoint 2: Contributor creates and syncs a fork](../assets/animation-steps/fork-based/step-2.png)
</details>

<details>
<summary>Step 3: Commit to a short branch in the fork</summary>

![Checkpoint 3: Commit to a short branch in the fork](../assets/animation-steps/fork-based/step-3.png)
</details>

<details>
<summary>Step 4: Open a proposal and run checks and review</summary>

![Checkpoint 4: Open a proposal and run checks and review](../assets/animation-steps/fork-based/step-4.png)
</details>

<details>
<summary>Step 5: Maintainer merges to upstream main</summary>

![Checkpoint 5: Maintainer merges to upstream main](../assets/animation-steps/fork-based/step-5.png)
</details>
</details>

In a fork-based workflow, contributors create a personal or team-owned copy (a fork) of the canonical repository, push branches to that copy, and propose changes back through a pull or merge request. The canonical repository remains under maintainer control.

Forking is a contribution and permission model, not a release strategy. Combine it with a clearly chosen integration workflow, such as GitHub Flow or trunk-based development.

## Typical workflow

1. Fork the canonical repository.
2. Add the canonical repository as an upstream remote and keep the fork's default branch synchronized.
3. Create a short topic branch in the fork and make a focused change.
4. Push the branch to the fork and open a proposal against the appropriate canonical branch.
5. Respond to review, pass required checks, and let an authorized maintainer merge.
6. Update or remove the fork branch after integration.

## Fits well when

- Contributors are external or should not have write access to the canonical repository.
- The project is open source or accepts contributions across organizational boundaries.
- Maintainers need a clear permission boundary around protected branches.

## Drawbacks and alternatives

- **Compared with shared topic branches:** Forks limit access and reduce the risk of accidental writes to the canonical project, but require additional remote and synchronization steps.
- **Compared with internal shared branches:** Forks scale to untrusted or occasional contributors; trusted team members may work faster with repository branches and scoped permissions.
- **Not a substitute for review:** A fork does not make submitted code safe. Review, automated checks, dependency controls, and maintainer judgment are still required.

## Common problems

- **Fork is behind upstream:** Fetch upstream, update the local base branch, and rebase or merge the topic branch according to project policy. Resolve conflicts locally and rerun checks before updating the proposal.
- **Proposal targets the wrong branch:** Change the base branch only after confirming the change is intended for that release/development line.
- **Contributor accidentally commits generated files or secrets:** Remove sensitive material immediately, rotate exposed credentials, and follow the project's incident process. A later Git commit does not erase the secret from history or clones.
- **Maintainer needs to modify a contribution:** Ask the contributor to update the branch, or use the hosting platform's approved maintainer-edit mechanism. Do not weaken canonical branch protections for convenience.

## Maintainer controls

Document contribution licensing and sign-off requirements where applicable, required checks, supported target branches, merge policy, and how reports of sensitive data should be handled. Avoid requesting credentials or private data in public issue threads.
