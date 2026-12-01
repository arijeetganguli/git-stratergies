# GitLab Flow

## Step-by-step walkthrough

<details>
<summary>Step 01 — Develop on the primary branch</summary>

![Step 01 of 05: Develop on the primary branch](../assets/strategy-steps/gitlab-flow/step-01.png)
</details>

<details>
<summary>Step 02 — Cut a release line when needed</summary>

![Step 02 of 05: Cut a release line when needed](../assets/strategy-steps/gitlab-flow/step-02.png)
</details>

<details>
<summary>Step 03 — Stabilize and test the release line</summary>

![Step 03 of 05: Stabilize and test the release line](../assets/strategy-steps/gitlab-flow/step-03.png)
</details>

<details>
<summary>Step 04 — Propagate release fixes back to main</summary>

![Step 04 of 05: Propagate release fixes back to main](../assets/strategy-steps/gitlab-flow/step-04.png)
</details>

<details>
<summary>Step 05 — Tag and deploy the verified release</summary>

![Step 05 of 05: Tag and deploy the verified release](../assets/strategy-steps/gitlab-flow/step-05.png)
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
