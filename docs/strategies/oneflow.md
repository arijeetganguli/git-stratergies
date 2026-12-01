# OneFlow

![Animated branching diagram: OneFlow integrates features into main, tags releases, and propagates hotfixes](../assets/animations/oneflow.gif)

<details>
<summary>Pause and inspect the animation step by step</summary>

GitHub autoplays the GIF above without playback controls. Expand a checkpoint below to hold that stage on screen.

<details>
<summary>Step 1: Use main as the shared development line</summary>

![Checkpoint 1: Use main as the shared development line](../assets/animation-steps/oneflow/step-1.png)
</details>

<details>
<summary>Step 2: Review and merge a short feature branch</summary>

![Checkpoint 2: Review and merge a short feature branch](../assets/animation-steps/oneflow/step-2.png)
</details>

<details>
<summary>Step 3: Identify a release with a version tag</summary>

![Checkpoint 3: Identify a release with a version tag](../assets/animation-steps/oneflow/step-3.png)
</details>

<details>
<summary>Step 4: Branch a hotfix from the affected release</summary>

![Checkpoint 4: Branch a hotfix from the affected release](../assets/animation-steps/oneflow/step-4.png)
</details>

<details>
<summary>Step 5: Propagate the fix back to main</summary>

![Checkpoint 5: Propagate the fix back to main](../assets/animation-steps/oneflow/step-5.png)
</details>
</details>

OneFlow is a lightweight convention for versioned projects that want one primary development line rather than Gitflow's permanent `develop` branch. Implementations vary; agree on the exact branch and tag rules before adopting the name.

## Common shape

- `main` contains integrated work and is the source for releases.
- Short-lived feature branches are reviewed and merged into `main`.
- Release versions are identified with tags; a release branch may be cut only when ongoing stabilization or support is required.
- A hotfix is based on the affected released commit or release branch, then propagated back to `main`.

## Fits well when

- The team wants a simple integration model but still needs named, versioned releases.
- A separate `develop` branch would duplicate the role of `main`.
- Most releases do not need an independent long-lived maintenance line.

## Drawbacks and alternatives

- **Compared with Gitflow:** Fewer long-lived branches and fewer mandatory merge paths, but less prescriptive separation between the next release and production.
- **Compared with plain GitHub Flow:** OneFlow can emphasize explicit version tags and hotfix conventions; if tags and ordinary pull requests are sufficient, the extra label may add no value.
- **Compared with release branches:** A tag identifies a release but does not accept ongoing fixes. If versions require independent maintenance, create release branches and define backports.
- The term is used inconsistently. A team that cannot explain its rules simply may be better served by documenting a custom `main` + tags workflow directly.

## Rules to publish

Document what commit gets tagged, who can create or sign tags, when a release branch is created, how a hotfix returns to `main`, and which old versions remain supported.
