# Gitflow

## Step-by-step walkthrough

<details>
<summary>Step 01 — Integrate upcoming work on develop</summary>

![Step 01 of 05: Integrate upcoming work on develop](../assets/strategy-steps/gitflow/step-01.png)
</details>

<details>
<summary>Step 02 — Merge feature branches to develop</summary>

![Step 02 of 05: Merge feature branches to develop](../assets/strategy-steps/gitflow/step-02.png)
</details>

<details>
<summary>Step 03 — Stabilize a release branch</summary>

![Step 03 of 05: Stabilize a release branch](../assets/strategy-steps/gitflow/step-03.png)
</details>

<details>
<summary>Step 04 — Tag main and merge fixes back</summary>

![Step 04 of 05: Tag main and merge fixes back](../assets/strategy-steps/gitflow/step-04.png)
</details>

<details>
<summary>Step 05 — Patch production via hotfix and propagate it</summary>

![Step 05 of 05: Patch production via hotfix and propagate it](../assets/strategy-steps/gitflow/step-05.png)
</details>

Gitflow is a structured model intended for versioned releases with separate development, release-stabilization, and production-maintenance paths. The classic model uses long-lived `main` and `develop` branches plus short-lived feature, release, and hotfix branches.

## Branch roles

- **`main`:** The history of production releases, commonly marked with version tags.
- **`develop`:** Integration branch for the next planned release.
- **Feature branches:** Branch from `develop`; merge back when the feature is complete.
- **Release branches:** Branch from `develop` when preparing a release; accept stabilization fixes, then merge to `main` and back to `develop`.
- **Hotfix branches:** Branch from `main` for urgent production fixes; merge to `main` and back to `develop` (and active release branches when required).

Teams often adapt these names and mechanics. Document the actual source and destination for every branch type.

## Typical release workflow

1. Develop features on short-lived branches based on `develop`.
2. Once scope is ready, create a release branch from `develop`.
3. Stabilize and validate that branch; avoid adding unrelated features.
4. Merge the release to `main`, tag the release, and merge applicable fixes back to `develop`.
5. For a production emergency, branch from the affected production commit, fix and test it, release it, then propagate the fix to every active line.

## Fits well when

- Releases are planned and versioned rather than continuously deployed.
- There is a genuine integration or stabilization phase.
- The organization needs to see upcoming work separately from production state.
- The team can reliably manage the merge paths and back-propagation.

## Drawbacks and alternatives

- **Compared with trunk-based development or GitHub Flow:** Gitflow offers explicit release isolation but adds long-lived branches, merge steps, and risk that code behaves differently after integration. If releases are frequent and trunk can remain safe, the overhead is usually not justified.
- **Compared with release branches only:** Gitflow prescribes a fuller branch lifecycle, including `develop` and hotfix branches. If only a stabilization branch is needed, trunk plus release branches is simpler.
- **Compared with tags and deployment controls:** A `main` branch representing production can be useful for release history, but tags and deployment records may provide the needed traceability with fewer permanent branches.
- **Hotfix complexity:** Every fix must reach the right active branches. Missing a merge-back creates recurring defects.

## Failure modes and controls

- Write down a merge-direction diagram; do not rely on branch names alone.
- Automate checks on all maintained branches.
- Track the exact production commit with immutable tags.
- After a hotfix, maintain a checklist of branches that need the change and verify each one.
- Periodically prune merged feature and retired release branches.
- Avoid keeping `develop` permanently unstable; unstable integration only delays discovery.

## Reconsider Gitflow when

Releases become frequent, feature branches remain open for long periods, teams routinely cherry-pick around the model, or merge-back omissions become common. Measure the actual isolation benefit against the maintenance burden.
