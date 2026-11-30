# Small and early-stage teams

## Starting recommendation

Use a single protected `main` branch with short-lived topic branches and lightweight review (a GitHub Flow-style workflow). If the team has strong collaboration habits and fast checks, direct commits to trunk may also work. Tag releases when traceability is useful; do not introduce a permanent `develop` branch unless it solves a real release problem.

## Why it fits

- Few branch types reduce coordination and documentation overhead.
- Changes can reach users frequently and feedback arrives early.
- Small teams can resolve review questions directly.

## Drawbacks and alternatives

- A small team may not have enough test automation to merge safely at high frequency. Start with the highest-value checks and keep risky changes small; do not pretend branch complexity compensates for missing validation.
- If customers need fixes on old versions, add release branches for supported versions and publish an end-of-life policy.
- If product releases require a genuine approval/stabilization window, create a release branch for that period instead of adopting all of Gitflow by default.
- With no reviewer available, a mandatory second approval may stall work. Agree on risk-based review rules, but retain required separation of duties where policy demands it.

## First policy to write

Define `main` protection, minimum checks, who reviews risky changes, what happens when `main` breaks, whether merge deploys, and how to roll back. Revisit when the team or product's support commitments grow.
