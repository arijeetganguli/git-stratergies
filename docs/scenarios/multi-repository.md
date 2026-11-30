# Multirepo strategy: one organization, several workflows

A multirepo (or polyrepo) organization stores components in separate repositories. It does **not** require every repository to use the same branching strategy. Choose a policy per repository based on its consumers, release cadence, support window, access boundary, and deployment risk.

![Monorepo, multirepo, and hybrid repository topology comparison](../assets/repository-topologies.svg)

## Separate the decisions

There are at least three decisions that are often confused:

1. **Repository topology:** which code belongs together?
2. **Branch workflow:** how does a change integrate and get released inside each repository?
3. **Cross-repository coordination:** how do compatible versions of related components get tested and promoted together?

One organization can have a trunk-based web service, a release-branch-based SDK, a fork-based open-source tool, and a GitOps configuration repository. The shared minimum should usually be security, provenance, review, and incident principles—not identical branch names.

## Example portfolio

| Repository type | Common fit | Possible branch/release approach | Special concern |
|---|---|---|---|
| Independently deployable service | Frequent deployments, backward-compatible APIs | Protected trunk + short-lived branches; tags for deployments | API compatibility and independently traceable artifacts |
| Versioned public SDK/library | Consumers pin versions and need fixes | Trunk for next work + release branches for supported major/minor lines | Compatibility matrix and backport ownership |
| Mobile or desktop application | Store review, staged rollout, slow client updates | Trunk + scheduled release train; short release branch during certification | Old clients coexist with new servers |
| Infrastructure/deployment configuration | Promotion and audit of environment changes | Protected trunk with plan/review checks; immutable deployment records | Never commit secrets; drift and rollback behavior |
| Open-source shared tool | External contributions | Fork-based contribution + protected default branch | Untrusted CI and contributor permissions |
| Internal experimental service | Rapid iteration, little compatibility commitment | Simplest protected trunk or lightweight GitHub Flow | Avoid imposing enterprise release machinery prematurely |

These are starting points, not templates. Validate the actual support contract and deployment dependencies.

## Coordinate changes across repositories

- Prefer backward-compatible API/schema changes and expand-contract migrations.
- Pin dependencies and record the versions used by each build.
- Use contract/integration tests across relevant repositories.
- For coordinated releases, maintain an explicit release manifest or version set; do not rely on synchronized branch names.
- Use automation for dependency updates and compatibility reporting.
- If an atomic cross-repository change is common and difficult to automate, reconsider whether those components belong in one repository.

## Avoid two extremes

- **Copying one branch policy to every repo** can impose release branches on services that do not need them, or leave maintained libraries without a backport process.
- **Uncoordinated custom processes everywhere** make security review, onboarding, and incident response inconsistent.

Set a small organization-wide baseline (protected default branch, review/check expectations, secret handling, release provenance, and ownership) and permit documented repo-level variations.

## Questions for a repository owner

- Who consumes this repository and how are versions supported?
- Can it deploy independently? Which other repos must be compatible?
- Is it trusted internal code, or does it accept external contributions?
- Does a release require a stabilization period or regulatory evidence?
- Who owns release tags, backports, dependency updates, and end of life?
- What should downstream teams do if a release or API contract breaks?
