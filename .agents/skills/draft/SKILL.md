---
name: draft
description: >
  Draft any written career output for Daniel Iván Parra Verde: cover letters, short-form application answers, CV bullet points, warm lead replies to recruiters, and LinkedIn outreach messages to founders or hiring managers. Use when asked to write or improve a cover letter, answer an application form question, tailor a CV bullet, reply to a recruiter, or write an outreach message. Enforces the canonical LaTeX cover letter format, persona-specific link strategy, and the no-em-dash rule.
---

# Career Draft

Read `_SKILL.md` for private context: role anchors, verified metrics, the cover letter template, and the outside-work rules every public draft must respect. Never leak private context into public files or git history. Paths below are relative to the repo root.

## Gotchas

- **NO EM DASHES** (`—`). Replace with commas, periods, or parentheses. No exceptions.
- Do not include compensation, rates, or negotiation context in any draft.
- NEVER invent unverified skills. Restrict to the verified achievements in `_SKILL.md`.
- Experience claim: exactly **+4 years** Python/ML.
- Check the outside-work rules in `_SKILL.md` before any public draft (LinkedIn posts, outreach, replies).
- Cover letter output path: `applications/<company>/<role>_cover_letter.md`
- PDF export: `make letter company="<company>" role="<role>"`

## Cover Letters

The canonical template path is in `_SKILL.md`.

```yaml
geometry: margin=1in
fontsize: 11pt
fontfamily: mathpazo
```

LaTeX structure: `\begin{flushleft}` sender block, `\vspace{1em}`, `\begin{flushleft}` addressee block, `\vspace{1em}`, `\textbf{Re: <Role Title>}`, body, then `Sincerely,` + `\vspace{1em}` + `\textbf{Daniel Iván Parra Verde}`.

Writing structure:
1. **Hook**: 1 sentence on a concrete production fact (metric, scale, tech).
2. **Body**: 2-3 paragraphs matching JD requirements, verifiable metrics, named technologies, production experience, AWS certifications and, if applicable, a work sample from a GitHub repository or live hosted demo. Every paragraph needs at least one metric.
3. **Stack pivot**: 1 sentence acknowledging a different cloud or tool if required.
4. **CTA**: 1 sentence call to action.

## Role Anchors

Pick the anchor role for the target track (Data Science, AI Engineering, ML Engineering) from `_SKILL.md`. Never overstate scale or ownership beyond what it records.

## Warm Lead & Recruiter Replies

Output: 3-4 sentences OR 2-3 bullets with line breaks for skimmability. Write the draft title at the top. Mirror the exact job title from the JD in the opening hook.

**Link strategy by persona:**

| Persona | Link |
|---|---|
| **Founders/Startups** | `https://github.com/danivpv/ml-platform` + `https://danivpv.com/blog` |
| **MLOps/Platform Recruiters** | `https://danivpv.com/blog` |
| **Agency Recruiters** | `https://danivpv.com` + `https://github.com/danivpv` |

Weave ONE domain URL naturally into the closing sentence. Never use robotic link dumps.

Categorization:
- **Founders**: 1 concrete metric matching their stack, agree to call.
- **Agency**: tight matrix (+4 yrs ML/AI), 0 for unknowns. Do not discuss compensation.
- **Academic/Unpaid**: politely decline.

## Other Output Types

- **Form answers**: concise, direct, within character limits.
- **CV bullets**: active verbs, quantifiable impact, zero line-wrap, 1-page XeLaTeX constraint.
- **Email replies**: concise and direct. End with a simple sign-off line (e.g. "Warm regards,"). Never generate a candidate signature, title, phone, links, or contact block; the candidate uses an automated client signature with verified Credly badges.
