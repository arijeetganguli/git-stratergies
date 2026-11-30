# Open-source projects

## Starting recommendation

Use a fork-based contribution model with a protected default branch and pull requests. Keep contributor topic branches short and merge changes into the default branch. For projects maintaining several supported versions, accept or backport changes onto explicitly documented release branches.

## Important decisions

- Which branch receives new features and bug fixes?
- Which older versions are supported, and until when?
- Which automated checks are required before review or merge?
- What contribution sign-off, licensing, or provenance checks apply?
- Who may create releases and tags?
- How should security issues be reported privately?

## Drawbacks and alternatives

- Forks protect the canonical repository and allow broad participation, but add remote synchronization and maintainer triage.
- A shared-branch model is faster for trusted collaborators, but giving all contributors write access is usually unnecessary.
- Requiring extensive manual review for every low-risk change can overwhelm maintainers. Automate routine checks and use clear contribution guidance without treating automation as a complete substitute for review.
- A single default branch is simple, but projects promising maintenance for older versions need a support matrix and release branches.

## Maintainer practices

Publish a contribution guide, security reporting route, supported-version policy, merge policy, and release process. Review CI permissions carefully: untrusted contributions must not receive secrets or privileged write tokens. Keep release tags and published artifacts traceable to reviewed commits.
