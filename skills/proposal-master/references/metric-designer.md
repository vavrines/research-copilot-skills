# Metric Designer

Purpose: convert broad research goals into metrics that are meaningful, measurable, and defensible.

## Metric construction

For each metric being designed, establish the following elements.

`quantity + evaluation domain + baseline/reference + target + measurement method + validation setting`

Example pattern:
> Relative error of [quantity] over [specified regime] versus [reference method/data] ≤ X%, verified on [benchmark / experiment / held-out cases].

## Good metric properties

- Directly reflects the scientific or engineering claim.
- Can be evaluated with resources available in the project.
- Baseline is explicit.
- Avoids measuring a proxy when the true target is accessible.
- Does not imply unsupported scope.
- Contains enough detail to prevent post-hoc reinterpretation.
- Distinguishes numerical benchmarking, experimental verification and
  system demonstration. Only present targets intended for formal assessment
  as commitments. Mark missing values for confirmation.

## Common failure modes

- “accuracy improved by 30%” without defining the error metric or baseline.
- “supports cross-condition prediction” with no range or held-out protocol.
- speedup claims that exclude preprocessing/training costs without stating so.
- “real-time” with no latency/hardware definition.
- metrics copied from a call but disconnected from the proposed method.

## Output

For an audit, compare the original wording, risk, revised metric and
verification route. For a wording request, give the metric in the requested
form, retaining any unknowns as explicit placeholders.
