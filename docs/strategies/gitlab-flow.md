# GitLab Flow

![Animated branching diagram: a release branch is cut from main, stabilized, and fixes are propagated back](../assets/animations/gitlab-flow.gif)

<details>
<summary>Pause and inspect the animation step by step</summary>

GitHub autoplays the GIF above without playback controls. Expand a checkpoint below to hold that stage on screen.

<details>
<summary>Step 1: Develop on the primary branch</summary>

![Checkpoint 1: Develop on the primary branch](../assets/animation-steps/gitlab-flow/step-1.png)
</details>

<details>
<summary>Step 2: Cut a release line when needed</summary>

![Checkpoint 2: Cut a release line when needed](../assets/animation-steps/gitlab-flow/step-2.png)
</details>

<details>
<summary>Step 3: Stabilize and test the release line</summary>

![Checkpoint 3: Stabilize and test the release line](../assets/animation-steps/gitlab-flow/step-3.png)
</details>

<details>
<summary>Step 4: Propagate release fixes back to main</summary>

![Checkpoint 4: Propagate release fixes back to main](../assets/animation-steps/gitlab-flow/step-4.png)
</details>

<details>
<summary>Step 5: Tag and deploy the verified release</summary>

![Checkpoint 5: Tag and deploy the verified release](../assets/animation-steps/gitlab-flow/step-5.png)
</details>
</details>

GitLab Flow is a family of workflows that combine topic branches with a primary development branch and, where needed, release or environment branches. The term is used in more than one way, so a team adopting it should document exactly what each branch represents and how changes move.

## Common variants

### With release branches

Develop on `main`; create a release branch for a release that needs stabilization or ongoing support. Fixes made on a release line are also merged or applied to `main`.

### With environment branches

Some teams use branches named for environments, promoting changes through branches such as `pre-production` and `production`. This is a convention, not a requirement. Branches can drift from one another, and a merge between environment branches may not prove that the exact same artifact was tested and deployed.

## Fits well when

- A team needs an understandable bridge between frequent development and controlled releases.
- Release branches are needed but a full Gitflow model would add unnecessary branch types.
- The team can clearly define promotion, ownership, and reverse-merge rules.

## Drawbacks and alternatives

- **Compared with trunk-based development:** Release/environment branches make promotion stages visible in Git, but introduce branch divergence and more merge work.
- **Compared with Gitflow:** It can use fewer permanent branch types and can be adapted to a simpler release model. The flexibility is also a drawback: teams may use the same name for materially different workflows.
- **Compared with CI/CD artifact promotion:** Environment branches are easy to inspect as code references; they can obscure whether the tested artifact is the one ultimately deployed. Prefer building once and promoting the immutable artifact when reproducibility matters.

## Guardrails

- Name the branch purpose and owner; specify whether it is a release line or an environment pointer.
- Define permitted merge directions and a regular reconciliation process.
- Use immutable build identifiers/tags and record what was deployed to each environment.
- Never treat a branch name as evidence that required review, testing, or production authorization occurred.
- Retire environment branches if the deployment system can represent promotion more reliably.
