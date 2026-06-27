# Stats

## Fit
1. Descriptive statistics, balance checks, missingness summaries, and sample characterization for formal analysis artifacts.
2. Table-1 style summaries and pre-model data screening.

## Exclusions
1. Do not use as a substitute for a causal estimator when the task requires one.
2. Do not overread descriptive comparisons as identification.

## Assumptions
1. Variable definitions and sample restrictions are already understood.
2. Group comparisons are interpreted descriptively unless the design supports stronger claims.
3. The analysis sample is the one actually used downstream.

## Diagnostics Required
1. Sample counts and missingness checks.
2. Basic variable range review.
3. Alignment with the actual analysis sample.
4. Balance checks should be read as descriptive unless paired with a design.

## Robustness Required
1. Sensitivity to key sample restrictions.
2. Alternative comparison groups where credible.
3. Re-run summaries after trimming or other sample-cleaning rules when they matter.

## Estimator Choices
1. Summary statistics and correlation tables.
2. Balance tables for treatment-control comparisons.
3. Missingness summaries and sample-characterization tables.

## Required Stata Packages
1. `estout`
2. `tabout`

## Implementation Support Defaults
1. `formal_default_language`: `stata`
2. `r`: `full`
3. `python`: `full`

## Implementation Support Trigger
1. Use `econometrics-stata` for descriptive estimation and balance diagnostics in Stata.
2. Downstream support here may include descriptive estimation and balance diagnostics.

Deep Reference: ../deep/stats-reference.md
