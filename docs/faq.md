# Git branching strategy FAQ

Short answers first; follow the linked guides for conditions, trade-offs, and operational detail.

## What is the best Git branching strategy?

There is no universally best strategy. For many teams that release frequently, protected trunk-based development with short-lived branches is a good starting point. Teams with real stabilization periods or several supported versions may need release branches. Use the [decision guide](decision-guide.md) to compare your constraints.

## Should a monorepo and a multirepo use the same branching strategy?

Not necessarily. Repository topology and branch workflow are separate decisions. A monorepo often benefits from shared integration and path-aware checks. Each repository in a multirepo organization can choose a workflow based on its release cadence, ownership, access boundaries, and support commitments. See the [monorepo guide](scenarios/monorepos.md) and [multirepo guide](scenarios/multi-repository.md).

## When should a team use Gitflow?

Gitflow can fit planned, versioned releases with a genuine integration and stabilization phase. Its extra long-lived branches and merge paths are often unnecessary for continuous delivery. Compare it with [trunk-based development](strategies/trunk-based.md) and [release branches](strategies/release-branches.md).

## Are release branches always needed?

No. Use a release branch when a release needs independent stabilization or ongoing maintenance. If a release only needs an immutable identifier and will not receive separate fixes, a tag may be enough.

## Are feature branches the same as GitHub Flow?

GitHub Flow uses short-lived topic branches with review and integration to a default branch. Feature branching is a broader practice and does not by itself specify review, release, or branch lifetime.

## Where should I start?

Read the [decision guide](decision-guide.md), [strategy comparison](strategy-comparison.md), and [scenario index](scenarios/README.md).
