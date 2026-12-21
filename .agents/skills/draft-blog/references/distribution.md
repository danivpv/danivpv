# Distribution Reference

How a finished post reaches readers. Paths are relative to the repo root.

## Cadence

- About one post every two months in the first half of 2027. The live schedule is in `blogs/<series-name>/plan.md`.
- Publish the blog on a **Tuesday**. In a holiday week, publish the blog when ready and hold the LinkedIn post for the first full work week.
- In months without a post, publish one LinkedIn post that reuses published material (a diagram and three points). Do not write study-notes posts.
- Only the ML Platform series is active. The AI Engineering series is paused, so there is no interleaving between series for now.

## LinkedIn

- Reuse the same skeleton for every post: the last-mile framing, a short list of what was built, the structural claim, and the closing question from the plan's CTA table.
- Stay online and reply to comments for the first 60 minutes after posting. That matters more than the exact hour.

## SEO and Canonical Syndication

- The source of truth is `https://danivpv.com/blog/<slug>`. Every syndicated copy sets its canonical URL there, so ranking authority stays on the personal domain.
- Keep each series a separate topical cluster: posts link within their series. A bridge post between series comes only once both have enough depth.

### Frontmatter Schema (Non-Negotiable)

Every draft (`blogs/<series-name>/<part-number>/<slug>.md`) uses:

```yaml
---
canonical_url: https://danivpv.com/blog/<slug>
published: false
series: ML Engineering
part: 1
title: "Full Post Title Here"
tags: [mlops, aws, python, engineering]
date: YYYY-MM-DD
summary: "Concise 1-2 sentence executive summary for portfolio cards and SEO meta tags."
cover_image:
---
```

## Publishing Workflow

- **Hub:** `../portfolio/content/blog/<slug>.md`, published first.
- **Spokes** (scripts in `.agents/skills/draft-blog/scripts/`, each pushes a **draft**):
  - `publish_devto.py`: dev.to, the primary syndication target. Needs `DEVTO_API_KEY`.
  - `publish_medium.py`: Medium; converts tables to lists. API access for new accounts is uncertain; check before relying on it.
  - `post_x_article.py`: X Articles via X API v2; not verified against the current API.

```bash
uv run python .agents/skills/draft-blog/scripts/publish_devto.py blogs/ml-platform/<part>/<slug>.md
uv run python .agents/skills/draft-blog/scripts/publish_medium.py blogs/ml-platform/<part>/<slug>.md
uv run python .agents/skills/draft-blog/scripts/post_x_article.py blogs/ml-platform/<part>/<slug>.md
```

The choice of primary platform (dev.to or Medium) is an open item in each series plan.
