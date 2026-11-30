# GitHub repository discoverability and answer-friendly docs

This project is intended to be read and contributed to as a GitHub repository, not published as a separate website. GitHub renders the README and Markdown files directly; repository owners cannot add arbitrary HTML `<meta>` tags or custom structured-data scripts to those pages.

## Make the GitHub repository easier to find

Set the repository's **About** description and topics on GitHub:

- Suggested description: `A practical, vendor-neutral guide to Git branching strategies for teams, including trade-offs, monorepo and multirepo workflows, release guidance, and recovery playbooks.`
- Suggested topics: `git`, `git-workflow`, `branching-strategy`, `trunk-based-development`, `gitflow`, `github-flow`, `monorepo`, `multirepo`, `version-control`, `developer-guide`

To update them, open the repository on GitHub, use the gear icon in the **About** panel to edit the description and website field, and add relevant repository topics. Leave the website field empty unless there is a real project website.

The README is the main landing page for repository visitors. Keep the project purpose, key terms, and links to the decision guide, strategy comparison, scenarios, and FAQ near the top. Use meaningful page titles, descriptive link text, and alt text for images.

## Make answers easy to understand and cite

- Put a direct, self-contained answer near the top of each guide.
- Use headings that match real questions, then explain assumptions, trade-offs, and when another option is better.
- Link a summary to the detailed strategy or scenario page.
- Keep diagrams accompanied by equivalent text and useful alt text.
- Prefer useful terminology and precise descriptions over repeated keywords.
- Keep advice factual, vendor-neutral where possible, and clear about limitations.

The [FAQ](faq.md) uses visible question-and-answer headings that work in GitHub's regular Markdown renderer. The README's `<details>` sections provide optional collapsible answers where GitHub supports them.

## What this repository does not do

There is no Jekyll configuration, GitHub Pages setup, sitemap, custom canonical URL, or custom `meta keywords` tag in this repository. GitHub controls the page metadata for its repository interface. Search and answer engines may index public GitHub content, but there is no guarantee of rankings or citations; clear, accurate, maintained documentation is the useful part we control.
