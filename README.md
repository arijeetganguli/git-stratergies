# Git Branching Strategies: A Practical Field Guide

A vendor-neutral handbook for choosing, adopting, and operating a Git branching strategy. It is designed for teams ranging from a solo maintainer to a large organization with multiple products, release trains, and compliance requirements.

There is no universally best branching model. The right choice depends on how often you release, how much work can safely integrate, how many supported versions you maintain, and what review or audit controls you need. This guide helps you make those trade-offs deliberately.

## Start here

1. Read the [decision guide](docs/decision-guide.md) and [strategy comparison](docs/strategy-comparison.md).
2. Choose a likely fit from the [scenario guides](docs/scenarios/).
3. Read the relevant [strategy guide](docs/strategies/).
4. Adapt the [team policy template](docs/templates/team-policy.md), then agree on it as a team.
5. Use the [adoption and migration playbook](docs/playbooks/adoption-and-migration.md) to roll it out.

## Contents

- [Decision guide](docs/decision-guide.md) — a guided set of questions and a decision tree.
- [Strategy comparison](docs/strategy-comparison.md) — workflows, best-fit conditions, drawbacks, and alternatives.
- [Strategy guides](docs/strategies/README.md) — trunk-based development, GitHub Flow, GitLab Flow, Gitflow, release branches, and fork-based contribution.
- [Scenario guides](docs/scenarios/README.md) — recommendations for team size, release cadence, open source, regulated work, monorepos, and multiple supported versions.
- [Playbooks](docs/playbooks/README.md) — adoption, hotfixes, conflicts, failed releases, and recovery.
- [Team policy template](docs/templates/team-policy.md) — a concise policy to customize and publish.
- [Glossary](docs/glossary.md) — terms used throughout this handbook.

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

No handbook can enumerate every combination of tooling, organization, and regulation. Use the scenario guides as decision aids, verify requirements with the people responsible for security and compliance, and document local exceptions.

## Contributing

Corrections, clearer examples, and additional scenario guides are welcome. Keep recommendations vendor-neutral, state the assumptions behind them, and include the drawbacks and operational cost of the proposed workflow. See [CONTRIBUTING.md](CONTRIBUTING.md).
