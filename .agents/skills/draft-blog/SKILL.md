---
name: draft-blog
description: >
  Draft or refine a blog post for Daniel Iván Parra Verde's engineering blog at danivpv.com/blog. Use when asked to write, draft, refine, or improve a blog post, section, hook, or intro. Applies strict voice rules (no em-dashes, concrete over vague, one thesis per post, ~9 min read target) for the ML Platform series (the AI Engineering series is paused).
---

# Write Blog Post

Read `_SKILL.md` for private authorial context (voice rules, anti-patterns, audience strategy, cadence). Read `references/voice_and_thesis.md` when making structural decisions about the hook, the body, the conclusion, or the series arc. Paths below are relative to the repo root.

## Gotchas

- **NEVER use em-dashes** (`—` or `--`). Use commas, colons, semicolons, or a new sentence.
- **Never cite `#` ASCII comment blocks** as code. Show actual executable code.
- **Never blindly append** sections when refining. Audit structure top-to-bottom.
- **Never link to floating branches** (`main`). Link to a specific commit hash.
- **Do not copy source docs into the blog folder.** PRDs, roadmaps, troubleshooting logs, and diagrams stay in the source repo. Markdown links use `https://github.com/<owner>/<repo>/blob/<sha>/...`. Images use `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...`. A `github.com/blob` URL is an HTML page and will not render as an image. If the diagram was committed after the code pin, code links keep the code SHA and the image uses the diagram SHA.
- **Target ~9 min read** (~1,800 words). Cut aggressively to this target. Save removed content to `blogs/<series-name>/<part-number>/_cuts.md` so it is available for future posts; never discard it.
- Write output to `blogs/<series-name>/<part-number>/<slug>.md` where `<slug>` is the exact string in `canonical_url`. The filename must be the slug, not `blog.md`.
- Portfolio integration path is `../portfolio/content/blog/<slug>.md` (not `portfolio_v2`).

## Inputs (ask for any missing)

1. Series name (`ml-platform`; `ai-engineering` is paused)
2. Part number and working title
3. What to write: `hook`, `intro`, `section: <name>`, `close`, or `full-draft`
4. Any additional constraints or focus areas

## Execution Workflow

1. **Update source-repo docs.** If the decision log is stale, edit it in the source repo (`../<series-name>/docs/`). Do not copy it into `blogs/`.

2. **Update the series plan** (`blogs/<series-name>/plan.md`). Ensure the thesis is precise, the CTA works natively on LinkedIn, the title sells, and the hook is authoritative. Ask the user questions to find the best hook. For schedule or scope changes, use the `realign` skill.

3. **Pin the source tree.** Record one commit SHA for the code and docs. Read the PRD (`docs/<series-name>-prd.md`) and `docs/road-to-prod.md` at that commit in the source repo, and link them in the post. Do not copy the files into `blogs/<series>/<part>/`.

4. **Draft the blog** to `blogs/<series-name>/<part-number>/<slug>.md`.

5. **Required elements, not fixed headings.** Let the thesis choose the section headings. Every post has:
   - a title and an opening hook (1-2 paragraphs) that states or provokes the thesis;
   - exactly one thesis, stated in one sentence somewhere in the first screen;
   - a body where every design claim links to code or config at the pinned commit, with the failure each decision prevents;
   - an honest section on what broke or what the build cannot prove yet (bugs as a short table or prose, 2 max);
   - exactly one conclusion that lands the thesis, bridges to the next part, and ends with the CTA question from the plan;
   - a blockquote author bio, then `### Appendix` (source code, decision log, bug log, key docs).

6. **Pattern paragraphs** (when a post presents patterns): `**Pattern Name.** Eliminates **[failure class].** [Prose explanation.] See [link to pinned commit file] and [official docs link].`

7. **Cutting aggressively.** When content exceeds the ~9 min target, save removed deep-dives, code sections, and trade-off discussions to `_cuts.md` in the part folder.

8. **Author bio.** Use a `>` blockquote (not `*italic*`) so it renders with the accent-colored left border in the portfolio renderer.

9. **Code snippets.** Explain what the design choice reveals, not how to run it. Numbers come only from measured values recorded in `plan.md` or the repo; never fabricated.

10. **Refinement (`--refine`).** Never blindly append. Audit top-to-bottom. Merge complementary ideas. Maintain exactly one conclusion section.

11. **Portfolio integration** (when finalized). Copy to `../portfolio/content/blog/<slug>.md`. The filename must match the slug from `canonical_url` in frontmatter exactly.

## Distribution

Read `references/distribution.md` when preparing to publish.
