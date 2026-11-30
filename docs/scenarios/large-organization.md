# Large and cross-functional organizations

Large teams do not automatically need a more complicated branch model. The primary challenge is coordinating ownership, review capacity, shared dependencies, and release risk across teams.

## Starting recommendation

Prefer one shared trunk per independently released product or repository, with short-lived changes, clear code ownership, automated checks, and explicit release controls. Use release branches only for products or versions that need independent stabilization or support. Use forks for contributors who should not have canonical write access.

## Organizational practices that matter

- Assign code ownership for sensitive or high-change areas.
- Define repository-level minimum checks and allow teams to add stricter requirements.
- Use compatible interfaces and staged migrations to reduce cross-team lockstep.
- Give reviewers clear service expectations and use small changes to limit review load.
- Make release ownership and incident coordination explicit.
- For a monorepo, use path-aware checks and ownership without creating a branch per team.

## Drawbacks and alternatives

- A shared trunk can create contention when teams integrate incompatible changes. Invest in compatibility, test isolation, and ownership boundaries; use separate repositories or release lines only when the products genuinely evolve independently.
- Short pull requests can overwhelm a small reviewer pool. Improve ownership and prioritization rather than adding long-lived integration branches that hide conflicts.
- Gitflow may make ownership and release scopes visible, but multiplies integration work as the number of teams and releases grows.
- Centralized release gates provide consistency but can become bottlenecks. Delegate decisions within documented guardrails.
