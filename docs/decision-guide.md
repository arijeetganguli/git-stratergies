# Choosing a branching strategy

Use this guide to narrow the options. A branching strategy defines how work is isolated, integrated, released, and maintained; it does not replace code review, testing, or release controls.

![A visual decision map for selecting a Git branching strategy by release cadence, supported versions, and repository access](assets/strategy-selector.svg)

## Questions to answer first

Write down answers as a team before picking a model:

1. **How often can you safely release?** On every change, daily, on a schedule, or only after a lengthy approval/stabilization period?
2. **Can incomplete work be integrated safely?** Do tests, modular design, and feature flags let you merge work before exposing it?
3. **How many versions must receive fixes at the same time?** One current version, a short support window, or multiple customer-specific lines?
4. **Who can write to the canonical repository?** Are contributors trusted collaborators, or should external contributors use forks?
5. **How much stabilization is required?** Is there a real test, certification, localization, or approval window that needs a frozen candidate?
6. **What is the team's integration pain?** Are long-lived branches causing conflicts, or are frequent integrations currently too risky?
7. **What controls are mandatory?** Required reviews, separation of duties, signed artifacts, traceability, or restricted release permissions?
8. **How many teams and products share the repository?** Can they integrate independently, or do they share code and release gates?

Avoid choosing based on team size alone. A small team with several supported releases may need release branches; a large team with strong automation may work directly from trunk.

## Quick decision tree

- **External contributors should not receive write access to the canonical repository?** Use a fork-based contribution model. Choose the integration/release flow separately (often trunk-based or GitHub Flow).
- **You deploy continuously or can deploy small changes frequently, and can hide incomplete work?** Prefer trunk-based development. GitHub Flow is a similar lightweight option when short feature branches and pull requests are the team's normal integration mechanism.
- **You release on a cadence and need a short, explicit stabilization window?** Consider a release branch, commonly paired with trunk-based development.
- **You must maintain several released versions independently?** Use release branches per supported line, with a documented fix-forward/backport policy. Keep feature development on trunk where possible.
- **You need distinct development, testing, and production promotion stages?** Model those stages in CI/CD and deployment environments first. Consider GitLab Flow's environment-oriented conventions only if they solve a real coordination problem; do not use permanent environment branches as an automatic substitute for deployments.
- **You have formal integration, release, and hotfix branches with planned versioned releases?** Gitflow may fit, but validate that its branch overhead is worth the isolation.
- **Your release is assembled from a scheduled set of changes?** Consider a release train. Use a release branch only when the train needs an isolated stabilization window or maintenance after shipping.
- **You want a lightweight `main` + feature branch model with release tags and occasional hotfixes?** Consider OneFlow, but be explicit about its tagging and hotfix merge-back conventions.
- **Several large features must remain in progress at once, may depend on one another, and must be released independently?** Consider [Parallel Feature Streams](strategies/parallel-feature-streams.md) if developers can keep branches synchronized and hide unready features behind reliable flags. It is an additive workflow pattern, not a replacement for a release policy.
- **You are choosing between one repository and many?** Decide repository topology separately using the [monorepo and multirepo guide](scenarios/multi-repository.md).
- **You are unsure?** Start with the simplest workflow that meets current constraints, measure integration and release pain, and revisit it after a defined trial.

## A practical selection method

### 1. Separate constraints from preferences

Constraints include a required approval period, a supported-version promise, or a permission boundary. Preferences include familiar branch names or a desire to see release candidates on a branch. Do not add a permanent branch to solve a problem a pipeline, tag, or access rule solves better.

### 2. Choose the integration point

Most teams should have one obvious shared integration branch, usually `main`. Define what "ready to merge" means: required tests, review, status checks, and any migration or compatibility requirements.

### 3. Decide how changes reach users

Specify whether merging deploys immediately, deploys to an internal environment, or merely makes a change eligible for a later release. If integrated code can remain disabled safely, feature flags can reduce the need for long-lived development branches. Flags have their own security, testing, and cleanup costs.

### 4. Decide how releases are represented

Use immutable tags to identify released commits. Add a release branch only when the release needs ongoing independent fixes or a genuine stabilization period. State who creates it, what may be merged into it, and how fixes return to trunk.

### 5. Test the policy against failure cases

Ask what happens when:

- a change breaks the default branch;
- a release candidate fails testing;
- a critical defect is found in production;
- a customer still runs an older supported version;
- a change must be reverted after deployment;
- a contributor cannot push to the canonical repository;
- two teams modify the same interface;
- an urgent fix must pass required review and audit controls.

If the answers rely on unwritten knowledge, the policy is incomplete.

## Signals to change strategy

Reconsider the workflow when long-lived branches routinely diverge, cherry-picks are frequently lost, releases require repeated manual merges, the default branch is often broken, or a new support/compliance obligation appears. Gather evidence first: branch lifetime, time-to-merge, failed build duration, release frequency, and backport volume.

Do not switch models solely because another organization uses a popular workflow. A transition costs time, retraining, and sometimes history cleanup; it should remove a demonstrated bottleneck.
