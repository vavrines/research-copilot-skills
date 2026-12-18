---
name: paper-master
description: >-
  Develop, diagnose, revise, or review scientific manuscripts.
  Use for paper story design, novelty/contribution assessment, section
  restructuring, title/abstract work, proof-to-claim checks, experiment
  design, reviewer reports, revision assessment, and journal-specific
  referee recommendations. Reviewer mode includes JCP, JFM, and CPC profiles.
  Triggers: academic writing, paper draft, manuscript review, revise draft,
  论文写作, 论文修改, 审稿意见.
---

# Paper Master

## Core principles

- Preserve the author's voice, technical meaning, notation and symbols.
  In a Chinese discussion of an English manuscript, comment in Chinese and
  keep quotations and manuscript edits in English unless directed otherwise.
- Match the strength of each claim to the evidence. Never invent results,
  citations or revisions. Flag missing support with `[CITATION NEEDED]` or
  `[VERIFY]` where appropriate.
- When judging novelty or asserting priority, combine domain knowledge with
  an active literature search. State what was checked and what remains
  uncertain. If search is unavailable, keep the judgment provisional.

## Choose the requested work

For a **local edit** (grammar, wording, notation, a title or a passage),
return the requested edit directly. Respect text-only requests. A local
edit alone calls for no literature search, full review or change log.

For substantive work, read only the guidance for the requested deliverable.
Combine modes when the user asks for multiple outputs.

- **Author** — for drafting, restructuring or planning the evidence for a
  manuscript, read [author.md](references/author.md).
- **Revision** — for follow-up or final-round reports, responses to
  referees and co-author edits, read [revision.md](references/revision.md).
  This guide covers the entire follow-up report, including the verdict.
- **Reviewer** — for a first-round report, advisor feedback or a fresh
  publication assessment, read [reviewer.md](references/reviewer.md).

## Targeted checks

A focused question can use a check directly. Keep checks internal unless
the findings affect the answer or the user asks for an audit.

- **Proof and claim.** Identify exactly what the theorem proves and under
  which assumptions. Check whether the numerical setup satisfies them.
  Distinguish local, linear or one-step results from global, nonlinear or
  long-time claims. Name any missing implication.
- **Claim strength.** For potentially overstated conclusions or comparisons,
  use [claim-auditor.md](../shared/claim-auditor.md).
- **Evidence status.** When tracing results to sources or distinguishing
  observations from inferences, use [evidence-checker.md](../shared/evidence-checker.md).
- **Venue fit.** When JCP, JFM or CPC standards matter to the decision,
  use the relevant section of [journal-profiles.md](references/journal-profiles.md).
- **Readiness assessment.** For a submission decision, use the **Manuscript**
  criteria in the [shared rubric](../shared/research-rubric.md). For research
  potential alone, use **Idea**. A request to assess against a rubric calls
  for a qualitative verdict with reasons. For a brief decision, stop after
  the decisive evidence. Omit scores and totals.
- **Numerical scoring.** Only when explicitly requested or required by the
  review form, read [research-scoring.md](../shared/research-scoring.md).
  First classify each item. Use **N/A** outside the contribution's scope
  and **Unknown** when an excerpt lacks the evidence to judge. Leave both
  unscored and exclude their maxima. A point range for every item still
  applies only to assessable items. Override this only if the user or form
  explicitly defines how to score missing or inapplicable evidence.
- **Style.** When calibrating structure or phrasing in the author's field,
  consult [exemplars.md](references/exemplars.md). Look up the relevant
  passage in a LaTeX source only if the summary is insufficient.

## Optional cases

When a judgment would benefit from precedent, apply
[few-shot-policy.md](../shared/few-shot-policy.md) and select by issue.

- [JCP contribution before experiments are complete](examples/01-jcp-innovation-first.md)
- [Proof scope](examples/02-proof-to-claim-audit.md)
- [Final-round review](examples/03-final-round-review.md)
- [Practical evidence for JCP](examples/04-practical-evidence-jcp.md)
- [Title grounded in the claim](examples/05-title-from-claim.md)
