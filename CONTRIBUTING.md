# Contributing

Thank you for helping make this handbook useful to teams with different constraints and levels of Git experience.

## What makes a useful contribution

- Describe the problem or decision the reader is trying to solve.
- State assumptions, such as release cadence, team permissions, and number of maintained versions.
- Explain the workflow concretely: branch purpose, merge direction, and release path.
- Include meaningful drawbacks and the situations where another strategy is a better fit.
- Prefer vendor-neutral terms; call out vendor-specific behavior where it matters.
- Link to authoritative documentation for product-specific or security-sensitive claims.
- Keep examples safe to copy and consistent with the guide's terminology.

## Editing guidance

- Use clear headings and short paragraphs.
- Explain jargon on first use or link to the [glossary](docs/glossary.md).
- Do not describe a strategy as universally best or imply that branch naming alone provides access control.
- Distinguish a branching strategy from related practices such as code review, CI, deployment, and feature flags.
- Update the relevant index or comparison page when adding a guide.

## Review checklist

Before submitting a change, check:

- Is the recommendation tied to explicit conditions?
- Are the operational costs and failure modes included?
- Does it tell readers how to recover from a common mistake?
- Are merge direction and branch deletion/retention clear?
- Does it avoid promising that Git history or a protected branch alone guarantees compliance?
