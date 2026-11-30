# Regulated or high-assurance teams

Regulation does not prescribe one universal branching strategy. Requirements vary by jurisdiction, product, and assurance framework. Confirm controls with the organization's compliance, security, and quality owners; this page is an engineering decision aid, not legal or compliance advice.

## Starting recommendation

Use a protected integration branch with enforced review, required automated checks, and traceable releases. Short-lived branches are often compatible with strong controls when review evidence and build provenance are retained. Add release branches when a specific version needs a controlled stabilization or maintenance period.

## Controls to design independently of branch names

- Enforce required approvals and separation of duties where required.
- Record the change request, reviewer decisions, checks, and resulting commit.
- Restrict who can modify branch protection, release tags, and deployment permissions.
- Build from reviewed commits and preserve artifact provenance and deployment records.
- Keep secrets outside Git; use managed secret storage and least-privilege automation.
- Define how emergency changes are approved, tested, documented, and retrospectively reviewed if policy permits.
- Retain evidence for the period and in the system required by the governing policy.

## Drawbacks and alternatives

- Gitflow and release branches can make stabilization scope visible, but branch existence is not proof of approval or validation. They add merge-back obligations and can split evidence across histories.
- Trunk-based development can provide frequent, traceable integration, but requires fast trustworthy checks and a clearly controlled release process.
- Direct commits may reduce delay but can conflict with required review or separation-of-duty controls; use only if explicitly permitted and supported by equivalent evidence.
- Environment branches may appear to provide a promotion trail, but immutable artifact promotion plus deployment records is often clearer.

## Operational warning

Do not weaken mandatory controls for a hotfix. Predefine an emergency path that preserves the required authorization and evidence, and test that process before an incident. Branch protection must be complemented by identity, permission, CI, artifact, and deployment controls.
