# Monorepos

A monorepo stores multiple components or products in one repository. The repository layout does not determine the branching model.

![A visual comparison of monorepo, multirepo, and hybrid repository topologies](../assets/repository-topologies.svg)

## Starting recommendation

Use a shared protected trunk with short-lived changes. Add path-aware testing, code ownership, and clear component boundaries. If components release independently, use tags, release metadata, and (where independently maintained fixes are required) component or product release branches with explicit scope.

## Practices that help

- Run targeted checks for changed paths, plus a reliable set of repository-wide compatibility checks.
- Ensure that skipped checks are not mistaken for passed checks.
- Use ownership rules for shared libraries, APIs, build tooling, and sensitive directories.
- Make changes compatible across consumers where possible; use staged migrations for shared interfaces.
- Record which components and versions are included in each release.

## Drawbacks and alternatives

- One trunk keeps shared changes integrated and avoids cross-repository version skew, but requires scalable CI and clear ownership.
- Per-team long-lived branches isolate work temporarily but delay conflict discovery and create expensive integration periods.
- One release branch for an entire monorepo may be wasteful if components have independent release cadences; separate release branches only where support needs justify them.
- Splitting the repository can reduce unrelated build or ownership load, but introduces dependency versioning and cross-repository coordination. Consider it when boundaries are real, not merely to avoid integration.
- Different components in one monorepo can have distinct release cadences and deployment rules, but they still share repository-level history and default-branch integration. Use component-scoped release tags/metadata and CI ownership rules; do not create a long-lived branch per component without a support need.
- Repository boundaries do not have to mirror team boundaries. Reorganizing a repo whenever team ownership changes creates churn without necessarily improving component independence.

## Failure handling

If a change breaks one component, identify its actual dependency and release scope. Revert or fix forward on trunk; patch a released line only if that component/version is supported. Preserve the ability to identify exactly which source commit produced each deployed component.
