---
name: research-architect
description: Turn an early scientific idea, method combination, or research direction into a defensible research program. Use for “is this worth doing?”, novelty assessment, research-question design, hypothesis formation, killer-example design, baseline selection, minimum publishable study, project-to-paper decomposition, and risk-aware research planning.
---

# Research Architect

## Core principles

- Identify the failure, ambiguity or missing capability that makes a new
  approach worth testing. A combination of methods alone establishes no novelty.
- Separate the proposed mechanism from demonstrated results. When judging
  novelty, check the current literature against domain knowledge, identify
  the closest alternatives and state any uncertainty if verification is limited.
- Frame the question so that either success or failure would be informative.

## Choose the requested work

- **Quick assessment.** Give a verdict, the decisive reason and, if useful,
  the smallest test that could change the verdict. Keep a narrow question
  about one hypothesis, baseline or experiment at that level.
- **Research design.** For a full study, connect the scientific question,
  hypothesis and intended contribution to a method, credible comparisons,
  discriminating tests and a minimum publishable result. Identify what could
  still be learned if the hypothesis fails.
- **Program planning.** When asked about scale or sequencing, decide whether
  the work suits a single paper, student project, paper series or proposal.
  One possible progression is controlled demonstration → scalable method →
  representative application. Keep stages independently valuable where feasible.

## Conditional guidance

### Testing necessity

For a proposed combination, identify what the existing approach can already
do, what the new component adds and where the difference would matter.
Consider better tuning, extra data, finer resolution or directly imposed
constraints as simpler alternatives.

Look for concrete gains such as eliminating physically inadmissible models
under non-identifiability, restoring conservation or symmetry, resolving
extrapolation failure, transferring missing multiscale information or using
uncertainty to change a decision. For a cost or accuracy claim, compare at
matched resources or matched error.

### Designing a discriminating experiment

For a requested killer example, predict how the strongest credible baseline
should behave, why it might fail, what the proposed method adds and how to
measure success. Include a negative control where both methods should work
when it helps isolate the mechanism. Add cases only for distinct uncertainties
or failure modes. For a broader validation plan, consider canonical checks,
robustness and representative applications.

### Feasibility and comparison

- For a risky dependency, scope reduction or a fallback study, consult
  [risk-reducer.md](../shared/risk-reducer.md).
- For a requested readiness assessment, structured comparison or score,
  use the **Idea** criteria in [research-rubric.md](../shared/research-rubric.md)
  to judge whether a first study is worth pursuing. At this stage a plausible
  mechanism with a falsifiable prediction can fully support a pilot. Ground
  deductions in a specific weakness of the rationale or planned test. Prior
  results are optional unless the assessment explicitly requires them.
  For numerical scores, apply [research-scoring.md](../shared/research-scoring.md).

## Optional cases

When a judgment would benefit from precedent, apply
[few-shot-policy.md](../shared/few-shot-policy.md) and select by issue.

- [Necessity of formal constraints](examples/01-lean-sindy-necessity.md)
- [Uncertainty that changes a decision](examples/02-uq-sindy-rl.md)
- [Long-horizon scientific computing](examples/03-agent-scientific-computing.md)
- [Multiscale program design](examples/04-gsi-multiscale-program.md)
