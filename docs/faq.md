---
layout: default
title: Git Branching Strategy FAQ
description: Direct answers to common questions about Git branching workflows, Gitflow, trunk-based development, monorepos, multirepos, and release branches.
keywords:
  - Git branching strategy FAQ
  - what is the best Git branching strategy
  - monorepo or multirepo branching
  - Gitflow vs trunk-based development
permalink: /faq/
faq:
  - question: What is the best Git branching strategy?
    answer: There is no universal best strategy. Frequent integration with a protected trunk and short-lived branches suits many teams; release branches are useful when versions need independent stabilization or support.
  - question: Should a monorepo and a multirepo use the same branching strategy?
    answer: Not necessarily. Repository topology and branch workflow are separate decisions. A monorepo often benefits from shared integration, while independent multirepos may choose different workflows according to release cadence, ownership, and support needs.
  - question: When should a team use Gitflow?
    answer: Gitflow can fit planned, versioned releases with a genuine integration and stabilization phase. Its extra long-lived branches and merge paths are often unnecessary for continuous delivery.
  - question: Are release branches always needed?
    answer: No. Use a release branch when a release needs independent stabilization or maintenance. If a release only needs an immutable identifier, a tag may be enough.
  - question: Are feature branches the same as GitHub Flow?
    answer: GitHub Flow uses short-lived topic branches with review and integration to a default branch. Feature branching is a broader pattern and does not by itself specify review, release, or branch lifetime.
---

# Git branching strategy FAQ

Short, direct answers to common questions. For the decision process and caveats, follow the linked guides.

{% for item in page.faq %}
## {{ item.question }}

{{ item.answer }}
{% endfor %}

## What should I read next?

- [Decision guide](decision-guide.md)
- [Strategy comparison](strategy-comparison.md)
- [Monorepo and multirepo scenarios](scenarios/multi-repository.md)
