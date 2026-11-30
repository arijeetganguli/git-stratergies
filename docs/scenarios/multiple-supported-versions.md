# Multiple supported versions

When customers run several versions that still receive fixes, one trunk alone is not enough to represent the support obligation. Branches can help, but every active line adds test, security, and backport work.

## Starting recommendation

Develop new work on `main`; maintain a release branch for each supported version that needs independent fixes. Publish the support matrix, security-fix policy, branch owner, and end-of-life date. Tag releases immutably.

## Fix workflow

1. Determine every affected supported version.
2. Make and review the fix on the most appropriate development line.
3. Apply it to each affected release branch using the documented merge or cherry-pick policy.
4. Run checks on each target branch and confirm the correction is in the release notes/build.
5. Record completed backports and any intentionally excluded versions.

For a defect present only on an older line, fix that line and propagate forward where applicable. Do not blindly merge an old branch into `main` if it would reintroduce obsolete behavior.

## Drawbacks and alternatives

- Branches let versions evolve and receive fixes independently, but increase CI matrix size, merge work, and exposure to missed security backports.
- Supporting only the latest version reduces branch maintenance, but is a product/support decision that must be communicated before customers rely on older lines.
- A long-lived branch per customer can isolate customization but tends to accumulate divergence. Prefer configuration, extension points, or separately versioned products where possible.

## Keep the matrix sustainable

Set a maximum number of supported lines, automate backport tracking where available, review branch access, test all supported lines, and retire branches promptly at end of life. A version without an owner and test path is not a sustainable support commitment.
