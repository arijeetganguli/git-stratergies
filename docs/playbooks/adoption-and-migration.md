# Adopting or changing a branching strategy

Changing branch rules affects daily work and release safety. Make the smallest change that removes a demonstrated problem.

## 1. Baseline the current workflow

Collect a few weeks of evidence where possible:

- typical and maximum topic-branch age;
- time waiting for review;
- time from merge to release;
- frequency and duration of broken default-branch builds;
- number of supported release lines and backports;
- common causes of merge conflicts or release delays.

Ask developers, reviewers, release owners, and support teams what currently blocks them.

## 2. State the problem and constraints

Write one or two measurable goals, such as reducing median branch age or ensuring supported releases receive security fixes. Record non-negotiable permissions, approvals, compatibility requirements, and support commitments.

## 3. Choose the simplest model that meets them

Use the [decision guide](../decision-guide.md) and compare costs in the [strategy comparison](../strategy-comparison.md). Specify the meaning of each branch, allowed merge directions, release/tag behavior, and who owns exceptions.

## 4. Trial and prepare

- Choose a low-risk repository or product slice.
- Update branch protection and required checks before asking people to change habits.
- Publish a concise policy and examples for common changes.
- Train maintainers on hotfix, revert, release, and backport paths.
- Confirm CI and deployment triggers do not accidentally act on newly named branches.
- Preserve access to old release lines that still need support.

## 5. Transition existing branches

Inventory open branches and classify each as active work, release maintenance, or abandoned. Agree with owners whether to merge, rebase, close, or archive. Avoid bulk history rewrites on shared branches. For each in-flight release, record its source commit and decide whether it completes under the old process or moves to the new one.

## 6. Review after the trial

Compare the same measures against baseline. Ask whether the model reduced the original pain and whether it introduced queues, failures, or unowned work. Keep, adjust, or roll back the process change based on evidence.

## Migration cautions

- Do not rename or delete a branch without checking CI, release automation, documentation, and contributor clones.
- Do not rewrite published/shared history merely to make it look like the new model.
- Do not leave an old supported release without a named owner.
- Branch strategy changes do not migrate deployment permissions, secrets, or audit evidence automatically.
