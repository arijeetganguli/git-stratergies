# Git Branching Strategies: A Practical Field Guide

A vendor-neutral handbook for choosing, adopting, and operating a Git branching strategy. Compare trunk-based development, GitHub Flow, GitLab Flow, Gitflow, Parallel Feature Streams, release branches, and other workflows for teams ranging from a solo maintainer to a large organization with multiple products, release trains, and compliance requirements.

There is no universally best branching model. The right choice depends on how often you release, how much work can safely integrate, how many supported versions you maintain, and what review or audit controls you need. This guide helps you make those trade-offs deliberately.

## Start here

1. Read the [decision guide](docs/decision-guide.md) and [strategy comparison](docs/strategy-comparison.md).
2. Choose a likely fit from the [scenario guides](docs/scenarios/README.md), including [monorepos](docs/scenarios/monorepos.md) and [multirepos](docs/scenarios/multi-repository.md).
3. Read the relevant [strategy guide index](docs/strategies/README.md).
4. Adapt the [team policy template](docs/templates/team-policy.md), then agree on it as a team.
5. Use the [adoption and migration playbook](docs/playbooks/adoption-and-migration.md) to roll it out.

## Choose a workflow visually

The diagrams are clickable shortcuts to the related guidance.

<a href="docs/decision-guide.md"><img src="docs/assets/strategy-selector.svg" alt="Git branching strategy decision map: choose based on release cadence, supported versions, and contributor access" width="100%"></a>

The strategy animations autoplay on GitHub. Since GitHub does not provide playback controls for GIFs, each strategy guide also has numbered, expandable checkpoints for inspecting and discussing one step at a time.

| I need to... | Start with... |
|---|---|
| Integrate and release small changes often | [Trunk-based development](docs/strategies/trunk-based.md) or [GitHub Flow](docs/strategies/github-flow.md) |
| Stabilize a scheduled release | [Release branches](docs/strategies/release-branches.md) or [release trains](docs/strategies/release-trains.md) |
| Maintain older supported versions | [Release branches](docs/strategies/release-branches.md) |
| Develop several long-running features in parallel and release them independently | [Parallel Feature Streams](docs/strategies/parallel-feature-streams.md) |
| Accept contributions without granting repository write access | [Fork-based contribution](docs/strategies/fork-based.md) |
| Coordinate work across many repositories | [Multirepo guidance](docs/scenarios/multi-repository.md) |
| Let components share code and change together | [Monorepo guidance](docs/scenarios/monorepos.md) |

## Contents

- [Decision guide](docs/decision-guide.md) — a guided set of questions and a decision tree.
- [Strategy comparison](docs/strategy-comparison.md) — workflows, best-fit conditions, drawbacks, and alternatives.
- [Strategy guides](docs/strategies/README.md) — trunk-based development, feature branching, Parallel Feature Streams, GitHub Flow, GitLab Flow, Gitflow, OneFlow, release branches, release trains, and fork-based contribution.
- [Scenario guides](docs/scenarios/README.md) — recommendations for team size, release cadence, open source, regulated work, monorepos, multirepos, and multiple supported versions.
- [Playbooks](docs/playbooks/README.md) — adoption, hotfixes, conflicts, failed releases, and recovery.
- [Team policy template](docs/templates/team-policy.md) — a concise policy to customize and publish.
- [Glossary](docs/glossary.md) — terms used throughout this handbook.
- [Frequently asked questions](docs/faq.md) — concise answers to common branching-strategy questions.
- [GitHub repository discoverability](docs/seo-and-aeo.md) — repository description/topics and answer-friendly Markdown guidance.

## The short version

For many continuously deployed products, start with trunk-based development or GitHub Flow: keep branches short-lived, integrate frequently, protect the default branch, and control incomplete or risky functionality with tests and feature flags. Choose Gitflow or release branches when you genuinely need long stabilization periods or several maintained release lines. Use a fork-based contribution model when contributors should not have write access to the canonical repository.

These are starting points, not prescriptions. A team can combine practices, but every additional long-lived branch and special merge path has a coordination and maintenance cost.

## Principles used in this handbook

- Keep the number and lifetime of branches as small as the product's release needs allow.
- Treat the default branch as the shared integration point and keep it in a known-good state.
- Prefer small, reviewable changes and automated checks over long-lived isolation.
- Separate "code is integrated" from "code is enabled for users" when appropriate.
- Maintain release branches only for versions that actually need independent support.
- Make branch ownership, merge direction, release responsibility, and recovery steps explicit.
- Revisit the strategy when the team's constraints change.

## Scope and limitations

This handbook focuses on collaboration and release workflows built around Git branches. It does not prescribe a particular hosting service, CI provider, deployment system, or compliance framework. Vendor features such as pull requests, merge requests, protected branches, and required checks are implementation mechanisms; equivalent controls may exist under different names.

No finite guide can enumerate every possible branch naming convention or combination of tooling, organization, and regulation. The aim is to cover the common strategy families and the decisions that change their suitability. Use the scenario guides as decision aids, verify requirements with the people responsible for security and compliance, and document local exceptions.

## Frequently asked questions

<details>
<summary>What is the best Git branching strategy?</summary>

There is no single best strategy. For many teams that release frequently, short-lived branches around a protected trunk are a good starting point. Teams with long stabilization periods or multiple supported versions may need release branches. Use the [decision guide](docs/decision-guide.md) to compare your constraints.
</details>

<details>
<summary>Should monorepos and multirepos use different branching strategies?</summary>

They can. A repository's topology and its branching workflow are separate choices. Monorepos often benefit from a shared trunk and path-aware checks; independently owned multirepos can choose workflows based on each product's release cadence and support promise. See [monorepo guidance](docs/scenarios/monorepos.md) and [multirepo guidance](docs/scenarios/multi-repository.md).
</details>

<details>
<summary>Does Gitflow work for continuous deployment?</summary>

It can be adapted, but its long-lived `develop` branch and release/hotfix merge paths often add unnecessary steps for continuous deployment. Consider trunk-based development or GitHub Flow unless a real stabilization or version-support constraint justifies those branches.
</details>

<details>
<summary>Can I pause a strategy animation to discuss a step?</summary>

GitHub plays GIFs automatically and does not provide pause or frame-step controls. In each strategy guide, expand the checkpoint list and open a numbered step to view a static snapshot; the GIF remains available above as the moving overview.
</details>

## Contributing

Corrections, clearer examples, and additional scenario guides are welcome. Keep recommendations vendor-neutral, state the assumptions behind them, and include the drawbacks and operational cost of the proposed workflow. See [CONTRIBUTING.md](CONTRIBUTING.md).
