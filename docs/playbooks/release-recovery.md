# Failed releases and recovery

A failed release can mean a bad commit, artifact, configuration, migration, or deployment. First protect users and data; then restore a known-good state and investigate.

## Triage

1. Identify the affected service/version, deployment time, commit, artifact, and user impact.
2. Follow the incident process and assign a person to coordinate communication.
3. Decide whether to roll back the deployment, disable a feature, or fix forward. Consider irreversible data changes and compatibility before reverting.
4. Stop further promotion of the suspect artifact while preserving evidence and logs.

## Revert a code change

For changes already shared or released, create a new commit that reverses the unwanted change rather than deleting published history. Review the resulting diff, run checks, and deploy through the normal authorized path. A revert may itself conflict or affect later changes; verify behavior rather than assuming it restores the exact former state.

## Fix forward

If rollback is unsafe or the correction is small and well understood, prepare a focused fix from the affected current line. Review and test it, release a new immutable artifact, and record the relationship to the failed deployment.

## After service is restored

- Verify recovery from monitoring and user-facing behavior.
- Determine whether the root cause was code, tests, build, configuration, migration, or deployment.
- Preserve the failed and corrected artifact/commit identifiers.
- Add a regression test or operational guard where useful.
- Document any release branch backport and ensure the correction reaches ongoing development.
- Conduct a blameless review focused on system improvements.

Do not use `git reset` plus a force push to erase a released/shared commit. It does not undo a deployment and can make collaborator histories inconsistent.
