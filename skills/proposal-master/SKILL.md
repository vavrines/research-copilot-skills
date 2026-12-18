---
name: proposal-master
description: Develop, diagnose, restructure, or red-team scientific research proposals, calls, concept notes, and funding applications. Use when the user provides a call/template/draft or asks to turn a research direction into objectives, research contents, technical routes, metrics, innovations, feasibility, deliverables, or reviewer-ready proposal text.
---

# Proposal Master

## Core principles

- Follow the current call, template and requested section boundaries. Respect
  mandatory metrics, deliverables, duration, budget and technology readiness
  constraints where they apply.
- Separate the application need, engineering bottleneck and scientific
  question. Identify the mechanism, hypothesis or mathematical difficulty
  that could yield new knowledge.
- Keep achieved results, proposed targets and aspirations distinct. Never
  invent a baseline, threshold, citation or preliminary result.

## Choose the requested work

For a **local edit**, return the revised heading, sentence or passage in
the requested format. Keep any checks internal unless a material conflict
needs the user's attention. Use only the modes needed for the deliverable.

- **Architect.** For a full concept, develop the scientific question,
  objectives, research tasks, technical route, innovations, verification,
  feasibility and risks. Let the call and scientific dependencies determine
  the number of tasks. For a partial plan, develop only the requested part.
- **Diagnose.** Identify the structural gaps that most affect review,
  explain their consequences and suggest targeted repairs. A diagnosis
  alone does not require rewriting the draft.
- **Rewrite.** Resolve relevant inconsistencies before drafting. Deliver
  specific, proposal-ready prose. Include a separate diagnosis only if
  requested or needed to explain an unresolved choice.
- **Red-team.** Prioritize objections that could change a funding decision.
  Pair each with a repair or the evidence that would resolve it. Use the
  funder's review criteria when supplied.

## Conditional guidance

- **Objectives and tasks.** State the verifiable change each objective
  promises. Give tasks distinct scientific roles, such as mechanism,
  formulation and validation. For gaps between goals, tasks, metrics and
  deliverables, use [closure-checker.md](../shared/closure-checker.md).
- **Technical route.** Show how data, models and outputs pass between tasks.
  Make the determination of critical unknowns such as inflow or boundary
  conditions explicit.
- **Innovation.** Distinguish advances in theory, numerics or learning
  from integration and application. Explain what an AI component adds beyond
  existing physics or numerics. When judging novelty, check the literature
  and qualify any gaps in the search.
- **Assessment metrics.** To design or repair a metric, use
  [metric-designer.md](references/metric-designer.md).
- **Claims and support.** For overstatement, use
  [claim-auditor.md](../shared/claim-auditor.md). To check the provenance
  or status of evidence, use [evidence-checker.md](../shared/evidence-checker.md).
- **Feasibility.** For a fragile dependency or fallback plan, use
  [risk-reducer.md](../shared/risk-reducer.md).
- **Readiness and scoring.** Assess readiness qualitatively by default.
  Follow the funder's criteria or use **Proposal** in the
  [shared rubric](../shared/research-rubric.md). For requested scores,
  including individual criteria, apply the funder's scoring rules or the
  [scoring procedure](../shared/research-scoring.md). Distinguish a
  confirmed unmet requirement (0) from evidence unavailable to the
  reviewer (Unknown). Exclude Unknown and N/A from both sums and maxima.

## Optional cases

When a judgment would benefit from precedent, apply
[few-shot-policy.md](../shared/few-shot-policy.md) and select by issue.

- [Scientific question versus capability](examples/01-scientific-depth-vs-capability.md)
- [Reducing AI integration risk](examples/02-risk-downscope-ai-module.md)
- [Metric baselines](examples/03-metric-baseline-closure.md)
- [Distinct roles for research tasks](examples/04-three-content-closure.md)
