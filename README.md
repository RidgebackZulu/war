# WAR

Open-source intelligence reports on global military conflict. Fused. Unfiltered.

**Live site:** https://ridgebackzulu.github.io/war/

## Adding a New Article

1. Create a new file in `src/articles/` named `YYYY-MM-DD-slug.md`
2. Add front matter:

```yaml
---
layout: article.njk
title: "Your Report Title"
subtitle: "Brief description"
date: 2026-02-20
tags: [topic-tag]
classification: Open Source
author: Maximilian Intelligence Fusion
---
```

3. Write the article in Markdown below the front matter
4. Commit and push to `main` — GitHub Actions auto-deploys to `gh-pages`

## Supported Markdown Elements

- Standard headers, lists, tables, blockquotes
- Inline HTML for callout boxes:

```html
<div class="callout danger">
  <div class="callout-icon">⚠</div>
  <div class="callout-body">
    <div class="callout-title">Title</div>
    Body text here.
  </div>
</div>
```

- Callout types: `danger`, `warning`, `info`
- Status chips: `<span class="chip chip-red">Label</span>` (also: `chip-amber`, `chip-green`, `chip-navy`)

## Stack

- [Eleventy](https://www.11ty.dev/) static site generator
- GitHub Pages (deployed via `peaceiris/actions-gh-pages`)
- No build secrets required — uses `GITHUB_TOKEN`
