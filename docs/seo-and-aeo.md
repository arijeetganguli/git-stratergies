# SEO and answer-engine metadata

The repository includes a GitHub Pages/Jekyll setup so the handbook can be published as a crawlable site. Search metadata is useful only after Pages is enabled and the site builds successfully.

## Included

- `_config.yml` sets the site's title, description, language, canonical host, project `baseurl`, and metadata keywords.
- `jekyll-seo-tag` emits page title/description, canonical and social metadata, and structured site/page metadata.
- The custom head include emits a keywords tag and `robots` directive.
- The FAQ page includes concise question-and-answer content plus Schema.org `FAQPage` JSON-LD.
- `jekyll-sitemap` generates a sitemap for crawlers.
- The landing page uses descriptive headings, explanatory link text, and image alt text.

## Enable GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Select **Deploy from a branch**.
3. Choose `main` and the repository root (`/`) as the source, then save.
4. Wait for the Pages deployment to complete and check the published landing page, FAQ page, and generated `sitemap.xml`.
5. If the repository is renamed or served from a custom domain, update `url` and `baseurl` in `_config.yml` and verify canonical URLs.

The configured project-site path is `/git-stratergies`, matching the current repository name. GitHub Pages settings are hosted-side configuration; this repository cannot enable them on its own.

## SEO/AEO content practices

- Put the direct answer near the top of a question page, then add conditions and trade-offs.
- Use headings phrased around real reader questions, and link answers to their detailed guides.
- Keep each page focused and use accurate titles and descriptions; do not stuff keywords.
- Keep the FAQ visible in normal page content as well as structured data.
- Give diagrams useful alternative text and keep equivalent information in text.
- Recheck links, canonical URLs, sitemap output, and structured data after changing the site path or publishing setup.

## Limitations

Metadata does not guarantee rankings, citations, or inclusion in AI-generated answers. The `keywords` meta tag is provided for completeness but is not a meaningful ranking signal for major search engines. FAQ structured data helps describe page content; search engines control whether they show enhanced results. Clear, accurate, useful content and crawlable published pages matter more than metadata alone.
