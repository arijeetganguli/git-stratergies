# Fork-based contribution workflow

## Step-by-step walkthrough

<details>
<summary>Step 01 — Maintainer publishes the canonical project</summary>

![Step 01 of 05: Maintainer publishes the canonical project](../assets/strategy-steps/fork-based/step-01.png)
</details>

<details>
<summary>Step 02 — Contributor creates and syncs a fork</summary>

![Step 02 of 05: Contributor creates and syncs a fork](../assets/strategy-steps/fork-based/step-02.png)
</details>

<details>
<summary>Step 03 — Commit to a short branch in the fork</summary>

![Step 03 of 05: Commit to a short branch in the fork](../assets/strategy-steps/fork-based/step-03.png)
</details>

<details>
<summary>Step 04 — Open a proposal and run checks and review</summary>

![Step 04 of 05: Open a proposal and run checks and review](../assets/strategy-steps/fork-based/step-04.png)
</details>

<details>
<summary>Step 05 — Maintainer merges to upstream main</summary>

![Step 05 of 05: Maintainer merges to upstream main](../assets/strategy-steps/fork-based/step-05.png)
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
