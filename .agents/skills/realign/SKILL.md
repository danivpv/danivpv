---
name: realign
description: >
  Realign a project roadmap, blog series plan and career plan with what was actually built. Use at the end of a build scope, before writing the post about it, or whenever a constraint changes (an exam date, an approval, a new role, a scope that slipped). Also use when the user asks whether the plan still makes sense, what to build or write next, how to order the next parts, or to "align the roadmap with reality", even if they do not name this skill. Also use to plan a new series from scratch. Produces one dated plan with its top risks, then updates the planning files after the user agrees.
---

# Realign

Read `_SKILL.md` for the private file map, the constraints to weigh and lessons from earlier runs. Never copy its content into a public file.

Plans drift: a post promises what the build moved elsewhere, a title names a subsystem that was not built, a number in a hook was never measured, a dependency turns out not to exist. This skill finds that drift, says it plainly, and lands the corrections in the planning files themselves. It does not produce a standalone report: reports go stale and get deleted, while the plan, the roadmap and the backlog are what the next session reads.

## Workflow

1. **Get the author's intent first.** Ask, unless the conversation already says it: what the change was for, what is delivered, what is next, what is out of scope by design, and which numbers were measured. Analysis without intent gets redone, because the author's purpose changes which story is strongest and which gaps matter.

2. **Verify against reality.** Read the recent git history and the diff since the last realign, the roadmap, the decision log, the series plan, and the published posts (their promises are public). Treat the author's claims, reviewer reports and agent hand-backs as claims: check what you can, and label what you did not verify. Stay at the planning level; line-level fixes belong to code reviews.

3. **Name the mismatches up front.** One short table: what the plan says, what reality is, the consequence. Look for:
   - titles or theses that no longer match the build;
   - content a previous post promised that moved elsewhere;
   - numbers that were never measured, or that do not support the claim made with them;
   - dependency chains that are wrong in either direction (something believed to block work that does not, or the reverse);
   - docs that contradict the code or each other.

4. **Weigh the external constraints.** Build capacity and publishing cadence, exam domains and dates (fetch the official exam guide; do not rely on memory), any outside-work rules, the target roles and audience personas, and calendar effects on distribution (holiday weeks reach fewer readers).

5. **Recommend one plan.** A dated table with one row per post or scope: build weekends, publish date, exam domains it doubles as, and the one-line claim for the primary persona. Then what to defer, and the three biggest risks with a mitigation each. Push back when the author's plan has a flaw; when the author corrects you, say plainly that the correction is right and rebuild on it. Decide by the thesis, the dependencies and capacity, not by symmetry with earlier posts.

6. **Agree before writing.** Present the change scope file by file (what changes in each, and what stays) and wait for a yes. Decision log entries are written only after the design behind them is agreed.

7. **Apply.** Edit the fixed file set listed in `_SKILL.md`. Re-read each file right before editing it, because other agents may be working in the same repos. Keep public files free of private context. Never stage or commit; the user owns commits.

8. **Check execution readiness.** For each next scope, list the design decisions the docs do not answer yet (where something runs, what triggers it, what a gate blocks, what is deployed versus only synthesized). Offer a short design session before the first build day of that scope.

## Writing rules

- No em dashes. Use commas, colons, parentheses or a new sentence.
- Never invent metrics. A number appears only if it was measured, with how it was measured.
- One recommendation, not a menu. Short sentences, concrete nouns.
- Say what was not verified, and say what is a judgment call.

## Reply format

1. The mismatches table.
2. The recommended dated plan and the deferrals.
3. The three biggest risks.
4. The file-by-file change scope, ending with the question that asks for agreement.

After applying, report the files changed (public and private separately), anything you could not verify, and the open design decisions per next scope.
