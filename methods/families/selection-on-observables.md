# Selection on Observables

## Fit
1. Treatment effects under credible conditional ignorability, with observed covariates carrying the selection story.
2. Propensity-score, matching-family, and IPW-family estimators when overlap is workable.

## Exclusions
1. Do not use when a credible instrument, cutoff, or policy-timing design is available and stronger.
2. Do not force matching or weighting when overlap is weak or important confounders are unobserved.
3. Do not route here if treatment selection is not plausibly captured by observed pre-treatment covariates.

## Assumptions
1. Conditional independence or unconfoundedness given pre-treatment covariates.
2. Common support or overlap.
3. Covariates are measured before treatment.
4. The treatment definition is stable enough for balance-based adjustment.

## Diagnostics Required
1. Propensity-score or weight overlap check.
2. Covariate balance after matching or weighting.
3. Common-support trimming or weight stability review.
4. Check that the chosen covariate set is pre-treatment and substantively defensible.

## Robustness Required
1. Alternative propensity specifications or covariate sets.
2. Alternative matching or weighting choices.
3. Trimming, caliper, or stabilization sensitivity.
4. Compare against a regression-adjusted benchmark.

## Estimator Choices
1. Propensity score matching and nearest-neighbor or caliper matching.
2. Kernel or local matching when the design calls for smoother weights.
3. IPW, overlap weighting, or doubly robust AIPW when the setup fits.

## Required Stata Packages
1. `psmatch2`
2. `estout`

## Implementation Support Defaults
1. `formal_default_language`: `stata`
2. `r`: `full`
3. `python`: `conditional`

## Implementation Support Trigger
1. Use `econometrics-stata` for matching, weighting, and balance-diagnostic implementations in Stata.

Deep Reference: ../deep/selection-on-observables-reference.md
