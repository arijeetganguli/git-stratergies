# Governance tooling: an overlay for a chosen strategy

Branching strategy describes how a team integrates and releases changes. Governance tooling checks whether repository practices continue to follow the team's chosen rules. These are complementary concerns, not competing strategies.

## What this category can do

A repository governance or audit tool may help teams:

- identify stale, long-running, or unusually divergent branches;
- compare configured branch protections with observed settings;
- check branch naming against an agreed convention;
- compare branch state with a verified release or deployment baseline;
- report evidence, confidence, unavailable data, and unresolved findings;
- propose carefully controlled cleanup actions.

Use automation to surface evidence and inconsistencies; keep policy decisions and high-impact changes reviewable.

## Example: Git Governance Engine (`gitgov`)

The companion Git Governance Engine project is a CLI that audits local Git data and GitLab project state. Its documented focus includes branch lifecycle, protection drift, release baselines, and reports. The documented remediation path is `plan → approve → apply`; scans are read-only, and the current supported mutation is remote branch deletion after approval and apply-time checks.

This makes it a possible operational companion for teams whose repositories are on GitLab. It is **not another branching strategy** and does not replace choosing a workflow from this handbook.

### Important fit limits

- **Provider:** The project currently integrates with GitLab APIs. It is not a drop-in GitHub branch-protection or ruleset auditor. Its offline mode can use local Git evidence, but remote policy assessment and remediation require GitLab.
- **Strategy model field:** Configuration accepts `trunk_based`, `gitflow`, `release_train`, and `custom`. In the reviewed implementation, the model value is reported with a naming deviation; the actual check compares branch names against `allowed_branch_prefixes`. The selected model does not yet activate a full set of model-specific topology, merge-direction, or release rules.
- **Do not infer compliance from a clean report:** Missing provider capabilities or unavailable evidence must remain unresolved/inconclusive, not be treated as proof that controls passed.
- **Remediation:** Branch deletion can be destructive. Review the plan, explicitly approve the intended action, use dry-run where appropriate, and verify repository backups and retention policies. The tool does not automatically change branch protections.
- **Scope:** The tool's baseline and branch-lifecycle checks are useful when they match the repository's deployment and support model. They should not impose generic thresholds on every repository in a multirepo portfolio.

## How to use governance tooling with this handbook

1. Choose a strategy using the [decision guide](decision-guide.md).
2. Write down branch roles, naming rules, lifecycle limits, protected references, release baseline, and exceptions in the [team policy template](templates/team-policy.md).
3. Configure the audit tool to reflect that policy; don't treat its default branch prefixes or thresholds as universal.
4. Run read-only assessments first. Review evidence, unresolved reasons, false positives, and provider limitations with repository owners.
5. Introduce any remediation as a separate approved operational process with rollback and audit expectations.
6. Revisit the policy when releases, supported versions, repository topology, or hosting providers change.

For GitHub-hosted repositories, use GitHub branch protection/rulesets, required checks, code ownership, and CI as the provider-native controls. A GitLab-specific auditor can still be useful elsewhere in the same organization, but it is not the GitHub implementation.
