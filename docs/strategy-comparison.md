# Strategy comparison

The names below describe common patterns, not rigid standards. Teams often combine them—for example, trunk-based development with release branches, or GitHub Flow with fork-based contributions. Compare the operating model, not just the branch names.

| Strategy | Typical shape | Best fit | Main cost |
|---|---|---|---|
| [Trunk-based development](strategies/trunk-based.md) | One shared trunk; direct small commits or very short-lived branches | Frequent integration and delivery; strong automation | Requires discipline, fast feedback, and safe ways to manage incomplete work |
| [GitHub Flow](strategies/github-flow.md) | Short topic branch, review, merge to default branch, deploy | Teams using pull-request review and a continuously releasable default branch | Can turn into slow, oversized pull requests if branches live too long |
| [GitLab Flow](strategies/gitlab-flow.md) | Topic branches plus optional release or environment branches | Teams needing a bridge between development and controlled promotion/release | Environment branches can drift and create confusing merge directions |
| [Gitflow](strategies/gitflow.md) | `main`, `develop`, feature, release, and hotfix branches | Planned versioned releases with a real integration/stabilization phase | More branches, merges, and process; poor fit for continuous deployment |
| [OneFlow](strategies/oneflow.md) | `main`, short-lived feature branches, release tags, occasional hotfix branches | Teams seeking a lighter versioned-release convention | Less prescriptive; requires clear tag and hotfix rules |
| [Feature-branch workflow](strategies/feature-branching.md) | A branch per change, merged after completion/review | Isolating work that takes more than a day or needs review | Branch lifetime and batch size matter more than the name; long branches drift |
| [Parallel Feature Streams](strategies/parallel-feature-streams.md) | Several owned feature branches; only true code dependencies are stacked; ready code integrates to `main` behind flags | Long-running dependent or independent work developed in parallel and selectively enabled at release time | Branch drift, dependency/rebase coordination, and feature-flag complexity |
| [Release branches](strategies/release-branches.md) | Trunk for development plus one branch per release/support line | Stabilization windows or multiple supported versions | Backports and branch security/maintenance accumulate over time |
| [Release train](strategies/release-trains.md) | Changes target a regular release date; scope is selected by readiness | Predictable delivery windows across a product or portfolio | Scope cutoffs, missed-train delay, and train coordination |
| [Fork-based contribution](strategies/fork-based.md) | Contributors push to forks; proposals merge to canonical repository | Open source or restricted write access | Extra synchronization steps and maintainer triage |
| Environment branches | Persistent branch per environment (for example, test/stage/prod) | Rare cases where a branch itself must represent a reviewed promotion artifact | Branch drift, reverse merges, and unclear source of truth; often better handled by CI/CD |

![Visual comparison of trunk-based, topic-branch, and release-branch lifecycles](assets/branching-models.svg)

## Strategy combinations

These are common combinations rather than new named models:

- **Trunk + release branches:** default for a team that integrates frequently but maintains a few shipped versions.
- **GitHub Flow + forks:** common for open-source projects: short proposal branches in contributors' forks, merged into a protected upstream default branch.
- **Release train + trunk:** a predictable calendar with continuous integration; cut a short release branch only when the train needs stabilization.
- **Monorepo + component release metadata:** one integration history while components have separate versions and deployment schedules.
- **Multirepo + portfolio baseline:** each repository selects its own workflow, with shared minimum security and provenance controls.
- **Parallel Feature Streams + trunk/GitHub Flow:** long-running developer-owned branches converge on one protected `main`; feature flags control when merged functionality is enabled.
- **Parallel Feature Streams + release train:** the train selects tested, enabled features from `main`; unfinished work stays disabled or unmerged, not on a release/environment integration branch.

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
- **Parallel Feature Streams vs. ordinary feature branches:** Ordinary feature branches are usually short-lived and do not prescribe how multiple large changes depend on one another. PFS adds explicit owners, dependency stacks, frequent branch synchronization, and feature-flag release selection; this supports more parallel work at the cost of more branch and flag coordination.
- **Forks vs. shared branches:** Forks limit write permissions and protect the canonical repository. They add synchronization and review steps. Shared branches are simpler for trusted teams with appropriate repository permissions.
- **Environment branches vs. deployment promotion:** Branches make different snapshots visible, but merging them to promote code can obscure exactly what was tested. Building once and promoting the same immutable artifact through environments usually gives a clearer chain of custody.
- **Release train vs. release branch:** A train is a calendar and scope-selection policy; it does not require a long-lived branch. Create a branch only if the release needs code isolation after scope cutoff.
- **OneFlow vs. Gitflow:** OneFlow avoids a permanent `develop` branch and relies on `main`, tags, and targeted hotfixes. This is simpler, but conventions for release identification and maintenance need to be agreed by the team.

For detailed conditions and failure handling, read the corresponding [strategy guides](strategies/).
