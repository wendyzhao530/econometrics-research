# RDD

## Fit
1. Sharp or fuzzy cutoff-based assignment with local identification around a threshold.
2. Local effect estimation where the running variable and cutoff are credible.

## Exclusions
1. Do not use when treatment timing or an instrument away from a cutoff is the main design.
2. Do not force RDD when manipulation or coarse running-variable problems dominate.
3. Do not use if the cutoff is not substantively tied to assignment.

## Assumptions
1. Continuity of potential outcomes at the cutoff.
2. No precise manipulation around the threshold.
3. Interpretation remains local.
4. Fuzzy designs still need a strong first stage at the cutoff.

## Diagnostics Required
1. Discontinuity plot.
2. Density or manipulation tests.
3. Covariate balance near the cutoff.
4. Bandwidth and estimator disclosure.

## Robustness Required
1. Bandwidth sensitivity.
2. Alternative polynomial or local-estimation choices where justified.
3. Placebo or donut-hole checks when credible.
4. Recheck the design if the estimate changes sharply across bandwidths.

## Estimator Choices
1. Local linear RD is one supported form.
2. Fuzzy RD when assignment is imperfect at the cutoff.
3. Robust bias-corrected local estimators when the implementation asks for them.

## Required Stata Packages
1. `rdrobust`
2. `binsreg`
3. `nprobust`

## Implementation Support Defaults
1. `formal_default_language`: `stata`
2. `r`: `full`
3. `python`: `conditional`

## Implementation Support Trigger
1. Use `econometrics-stata` for bandwidth selection, density tests, and binscatter in Stata.

Deep Reference: ../deep/rdd-reference.md
