# Merge conflict playbook

A merge conflict means Git cannot automatically choose how to combine changes. The correct resolution depends on intended behavior, not on which side is labeled "ours" or "theirs."

## Safe resolution sequence

1. Confirm the target branch and intended merge/rebase direction.
2. Ensure unrelated local changes are committed or safely set aside.
3. Fetch the latest remote references and update the intended base according to team policy.
4. Start the merge or rebase locally.
5. Inspect each conflicted file and surrounding code. Understand both changes before editing.
6. Remove conflict markers and produce the intended combined behavior.
7. Run focused tests, then the required broader checks.
8. Review the final diff for accidentally removed code, generated files, or secrets.
9. Complete the merge/rebase and update the proposal. Ask the affected code owner when intent is unclear.

Useful read-only inspection commands:

```sh
git status
git diff --name-only --diff-filter=U
git diff
```

After resolving each file, stage only the intended files and follow the repository's merge/rebase policy. Do not select one side wholesale without understanding the effect.

## Shared-branch caution

Rebasing rewrites commit identities. Do not rebase a branch that teammates use unless the team explicitly coordinates the rewrite. Never force-push over a protected or shared branch to resolve a conflict. For a private topic branch, use the team's approved force-with-lease procedure only after confirming nobody else depends on its history.

## If the resolution is wrong

Before publishing, abort the in-progress operation using the matching `git merge --abort` or `git rebase --abort` command when safe. After changes have been shared, prefer a corrective commit or revert over rewriting shared history. If unsure, stop and ask the branch owner before pushing.
