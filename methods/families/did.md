# DID

## Fit
1. Treatment timing, policy rollout, pre/post variation with comparison groups, and event-study analysis.
2. Staggered adoption when the timing variation is the identifying feature.

## Exclusions
1. Do not use when threshold assignment, a valid instrument, or a single treated unit is the main design.
2. Do not use when the comparison group cannot plausibly supply a pre-treatment counterfactual.

## Assumptions
1. Parallel trends is substantively defensible.
2. Treatment timing, anticipation, and spillovers are understood.
3. Clustering matches the treatment-variation level.
4. The event-study window is rich enough to inspect pre-trends.

## Diagnostics Required
1. Validate treatment and control timing.
2. Assess pre-trends.
3. Check whether naive TWFE is inappropriate under staggered adoption.
4. Confirm the estimand matches ATT-style policy effects.

## Robustness Required
1. Event-study or equivalent dynamic evidence.
2. Placebo timing or group exercises where credible.
3. Sensitivity to control groups, anticipation windows, and clustering.
4. Compare against staggered-adoption robust estimators when treatment timing is uneven.

## Estimator Choices
1. 2x2 DID and TWFE are supported forms.
2. Event-study specifications for dynamic effects and pre-trend checks.
3. Staggered-adoption robust estimators when TWFE is not safe.

## Required Stata Packages
1. `reghdfe`, `did` for DID estimation support.
2. `coefplot`, `estout` for figures and tables.

## Implementation Support Defaults
1. `formal_default_language`: `stata`
2. `r`: `full`
3. `python`: `conditional`

## Implementation Support Trigger
1. Use `econometrics-stata` for Stata implementation, event-study coding, and diagnostics.

Deep Reference: ../deep/did-reference.md
