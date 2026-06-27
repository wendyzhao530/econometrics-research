# Synthetic Control

## Fit
1. One or a few treated aggregate units requiring a donor-pool counterfactual.
2. Settings where pre-treatment path matching is more important than many-unit timing variation.

## Exclusions
1. Do not use when many treated units with conventional timing variation make DID more natural.
2. Do not force SCM when pre-treatment fit is not credible.
3. Do not use if the donor pool is too small or contaminated by spillovers.

## Assumptions
1. The donor pool can approximate the treated unit before treatment.
2. Spillovers are limited.
3. Inference is placebo- or permutation-based.
4. Pre-treatment predictors are informative enough to construct a usable synthetic match.

## Diagnostics Required
1. Pre-treatment fit.
2. Treated-versus-synthetic path comparison.
3. Placebo or permutation inference.
4. MSPE or related fit diagnostics.

## Robustness Required
1. Donor-pool sensitivity.
2. Predictor-set sensitivity.
3. Pre-treatment window sensitivity.
4. Check whether the result depends on a single donor or a narrow donor set.

## Estimator Choices
1. Classic synthetic control is a supported form.
2. Augmented synthetic control when bias correction is needed.
3. Synthetic-DID style variants when the treated-control comparison needs a panel-style adjustment.

## Required Stata Packages
1. `synth`
2. `coefplot`
3. `estout`

## Implementation Support Defaults
1. `formal_default_language`: `stata`
2. `r`: `conditional`
3. `python`: `conditional`

## Implementation Support Trigger
1. Use `econometrics-stata` for donor-pool construction, synthetic weights, and placebo workflows in Stata.

Deep Reference: ../deep/synthetic-control-reference.md
