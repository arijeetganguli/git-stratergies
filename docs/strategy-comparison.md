# Strategy comparison

The names below describe common patterns, not rigid standards. Teams often combine them—for example, trunk-based development with release branches, or GitHub Flow with fork-based contributions. Compare the operating model, not just the branch names.

| Strategy | Typical shape | Best fit | Main cost |
|---|---|---|---|
| [Trunk-based development](strategies/trunk-based.md) | One shared trunk; direct small commits or very short-lived branches | Frequent integration and delivery; strong automation | Requires discipline, fast feedback, and safe ways to manage incomplete work |
| [GitHub Flow](strategies/github-flow.md) | Short topic branch, review, merge to default branch, deploy | Teams using pull-request review and a continuously releasable default branch | Can turn into slow, oversized pull requests if branches live too long |
| [GitLab Flow](strategies/gitlab-flow.md) | Topic branches plus optional release or environment branches | Teams needing a bridge between development and controlled promotion/release | Environment branches can drift and create confusing merge directions |
| [Gitflow](strategies/gitflow.md) | `main`, `develop`, feature, release, and hotfix branches | Planned versioned releases with a real integration/stabilization phase | More branches, merges, and process; poor fit for continuous deployment |
| [Release branches](strategies/release-branches.md) | Trunk for development plus one branch per release/support line | Stabilization windows or multiple supported versions | Backports and branch security/maintenance accumulate over time |
| [Fork-based contribution](strategies/fork-based.md) | Contributors push to forks; proposals merge to canonical repository | Open source or restricted write access | Extra synchronization steps and maintainer triage |
| Environment branches | Persistent branch per environment (for example, test/stage/prod) | Rare cases where a branch itself must represent a reviewed promotion artifact | Branch drift, reverse merges, and unclear source of truth; often better handled by CI/CD |

## Compare on the dimensions that matter

| Dimension | Questions to ask |
|---|---|
| Integration frequency | How quickly do changes reach the shared branch? What is the maximum tolerated branch age? |
| Release cadence | Does every good commit potentially ship, or is a release assembled and stabilized separately? |
| Parallel versions | How many lines receive fixes? Who owns backports and end-of-life decisions? |
| Review and permissions | Where are approvals enforced? Who can merge, tag, and deploy? |
| Failure recovery | Is a bad change reverted, fixed forward, or patched on a release line? |
| Automation | Are tests fast and reliable enough to provide feedback before merge? |
| Complexity | How many branch types, merge directions, and exceptions must the team remember? |

## Trade-offs in plain language

- **Trunk-based vs. Gitflow:** Trunk-based development reduces branch and merge overhead and supports frequent delivery; it demands frequent integration, reliable checks, and careful handling of incomplete work. Gitflow gives releases and stabilization a visible home; it adds process and makes continuous delivery less direct.
- **GitHub Flow vs. direct trunk-based work:** Short pull-request branches provide a clear review boundary and are easy for distributed collaborators to understand. Direct trunk work can reduce queue time for trusted teams but requires strong collaboration and fast checks. In practice, short-branch GitHub Flow is often a form of trunk-based development.
- **Release branches vs. one trunk:** Release branches allow fixes and validation for a shipped version without delaying ongoing development. They create backport obligations and can diverge. One trunk is simpler when only the latest version matters.
- **Forks vs. shared branches:** Forks limit write permissions and protect the canonical repository. They add synchronization and review steps. Shared branches are simpler for trusted teams with appropriate repository permissions.
- **Environment branches vs. deployment promotion:** Branches make different snapshots visible, but merging them to promote code can obscure exactly what was tested. Building once and promoting the same immutable artifact through environments usually gives a clearer chain of custody.

For detailed conditions and failure handling, read the corresponding [strategy guides](strategies/).
