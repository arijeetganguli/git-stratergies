# Hotfix playbook

A hotfix is urgent, but urgency does not make an unreviewed or untested change safe. Define this path in advance and preserve mandatory authorization, evidence, and security controls.

## Before the incident

Document who can declare an emergency, who approves the fix, which checks are mandatory, who can deploy, and where the event is recorded. Practice the procedure against a non-production service.

## Fix workflow

1. Identify the affected product, deployed commit/build, and all supported release lines.
2. Create a fix branch from the affected production commit or release branch—not from unrelated in-progress work.
3. Make the smallest correction and add a regression test where practical.
4. Obtain required review and run the minimum reliable checks. If policy permits any emergency exception, record its approver, scope, rationale, and follow-up checks.
5. Release from the verified commit and record the tag, artifact, and deployment.
6. Apply the fix to `main` and every other affected supported branch; test each target.
7. Confirm service health, communicate impact and resolution, and track follow-up work.

## Common traps

- Fixing only `main` when production runs an older release.
- Applying a fix to a release branch but forgetting to propagate it to ongoing development.
- Copying a commit to a branch without validating that branch's context.
- Skipping authorization or checks without recording an approved exception.
- Closing the incident without confirming the actual deployed version contains the fix.
