# Team Git workflow policy

> Copy this page into your team handbook and replace every bracketed value. Remove sections that do not apply, but record why an exception exists.

## Purpose and scope

- Repository/product: [name and scope]
- Workflow owner: [role/team]
- Last reviewed: [date]
- Review cadence: [for example, every six months or after a release incident]

## Chosen model

- Branching model: [trunk-based / GitHub Flow / GitLab Flow / Gitflow / trunk + release branches / other]
- Why it fits our constraints: [release cadence, supported versions, permission needs]
- Models considered and why not chosen: [include trade-offs and operational costs]

## Branch rules

| Branch type | Purpose | Created from | Changes allowed | Merge/retirement rule |
|---|---|---|---|---|
| `main` | [primary integration branch] | — | [review/check rules] | [never delete; protection owner] |
| [topic branch pattern] | [focused change] | [base] | [scope] | [delete after merge] |
| [release branch pattern] | [if used] | [release point] | [fixes permitted] | [support end date/process] |

Allowed merge directions: [state explicitly, including hotfix propagation].

## Reviews and checks

- Required approvals: [number/roles and exceptions]
- Required checks: [tests, build, security, compatibility]
- Merge method: [merge commit / squash / rebase / other]
- Who may alter protections: [role and audit process]
- What happens when required checks are unavailable: [approved fallback]

## Release and deployment

- Release cadence and owner: [details]
- Tag format and immutability: [format]
- Build artifact source and provenance record: [details]
- Promotion process: [how the same artifact is identified through environments]
- Rollback/fix-forward decision owner: [role]

## Hotfixes and support

- Emergency declaration/approval: [roles]
- Minimum tests and review: [controls]
- Supported versions and end-of-life dates: [link/table]
- Backport owner and tracking method: [details]
- Post-incident review expectation: [details]

## Team expectations

- Target maximum topic-branch age: [duration]
- Review response expectation: [time zone-aware expectation]
- How to report a broken default branch: [channel/person]
- How exceptions are approved and recorded: [details]

## Exceptions and change history

Record a time-bounded exception with owner, reason, affected branches, compensating controls, and expiry date. Review whether the exception should become policy or be removed.

| Date | Change | Reason | Approved by |
|---|---|---|---|
| [date] | [change] | [reason] | [role/name] |
