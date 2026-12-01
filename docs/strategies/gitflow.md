# Gitflow

![Animated branching diagram: Gitflow moves changes through feature, develop, release, main, and hotfix branches](../assets/animations/gitflow.gif)

<details>
<summary>Pause and inspect the animation step by step</summary>

GitHub autoplays the GIF above without playback controls. Expand a checkpoint below to hold that stage on screen.

<details>
<summary>Step 1: Integrate upcoming work on develop</summary>

![Checkpoint 1: Integrate upcoming work on develop](../assets/animation-steps/gitflow/step-1.png)
</details>

<details>
<summary>Step 2: Merge feature branches to develop</summary>

![Checkpoint 2: Merge feature branches to develop](../assets/animation-steps/gitflow/step-2.png)
</details>

<details>
<summary>Step 3: Stabilize a release branch</summary>

![Checkpoint 3: Stabilize a release branch](../assets/animation-steps/gitflow/step-3.png)
</details>

<details>
<summary>Step 4: Tag main and merge fixes back</summary>

![Checkpoint 4: Tag main and merge fixes back](../assets/animation-steps/gitflow/step-4.png)
</details>

<details>
<summary>Step 5: Patch production via hotfix and propagate it</summary>

![Checkpoint 5: Patch production via hotfix and propagate it](../assets/animation-steps/gitflow/step-5.png)
</details>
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
