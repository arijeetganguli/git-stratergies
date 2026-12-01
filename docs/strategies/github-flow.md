# GitHub Flow

## Step-by-step walkthrough

<details>
<summary>Step 01 — Start with a known-good main</summary>

![Step 01 of 05: Start with a known-good main](../assets/strategy-steps/github-flow/step-01.png)
</details>

<details>
<summary>Step 02 — Push a focused topic branch</summary>

![Step 02 of 05: Push a focused topic branch](../assets/strategy-steps/github-flow/step-02.png)
</details>

<details>
<summary>Step 03 — Open a pull request and run checks</summary>

![Step 03 of 05: Open a pull request and run checks](../assets/strategy-steps/github-flow/step-03.png)
</details>

<details>
<summary>Step 04 — Review, approve, and merge</summary>

![Step 04 of 05: Review, approve, and merge](../assets/strategy-steps/github-flow/step-04.png)
</details>

<details>
<summary>Step 05 — Deploy from main and delete the topic branch</summary>

![Step 05 of 05: Deploy from main and delete the topic branch](../assets/strategy-steps/github-flow/step-05.png)
</details>

GitHub Flow is a lightweight collaboration pattern: changes are proposed on short-lived branches, reviewed, merged to the default branch, and may then be deployed. It is not limited to GitHub; the same workflow can be implemented with other hosting services.

## Typical workflow

1. Ensure the default branch (`main`) is in a known-good state.
2. Create a descriptively named branch from the latest `main`.
3. Commit a focused change and push it.
4. Open a pull request early, describe the intent and test evidence, and request review.
5. Update the branch as needed; pass required checks and approvals.
6. Merge using the repository's chosen merge method.
7. Deploy from `main` or from a tagged commit; delete the topic branch when no longer needed.

## Fits well when

- Pull-request review is the team's primary collaboration and audit mechanism.
- The default branch can remain releasable.
- Changes are small enough to review and integrate quickly.
- The team deploys on merge or can release from the integrated branch.

## Drawbacks and alternatives

- **Compared with direct trunk-based development:** Pull requests make review visible and asynchronous, but add queue time and can encourage large batches. Keep branches small and set expectations for review turnaround.
- **Compared with Gitflow:** The workflow is simpler and supports frequent delivery, but does not define dedicated release and hotfix branch types. Add release branches only if version support or stabilization actually requires them.
- **Compared with fork-based contribution:** Internal collaborators can work with fewer remotes and permissions steps. External contributors may need forks if they cannot receive write access.
- **Compared with release branches:** A single default branch is simple when only the latest line matters; it does not by itself provide a place to maintain older versions.

## Failure handling

- If review reveals a broad or risky change, split it into smaller independently mergeable steps where possible.
- If checks fail after merge, pause further merges if necessary, revert or fix forward, and communicate the impact.
- If a production defect affects a supported prior version, patch the relevant release branch and ensure the correction reaches `main` as well.

## Guardrails

- Define required checks, reviewers, merge strategy, and deployment behavior in repository policy.
- Require the pull request to explain user impact, risk, and validation; avoid process for process's sake.
- Delete merged topic branches and discourage branches that live across multiple unrelated changes.
- Keep secrets, credentials, and production configuration out of Git; branch protection is not a secrets boundary.
