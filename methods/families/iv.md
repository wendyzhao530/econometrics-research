# IV

## Fit
1. Endogenous treatment or regressor with a defensible instrument and a relevance-plus-exclusion story.

## Exclusions
1. Do not force IV when no credible exclusion restriction survives scrutiny.
2. Do not use when treatment timing or cutoff assignment is the real identification device.
3. Do not route here when the design is really selection on observables, matching, or weighting.

## Assumptions
1. Instrument relevance.
2. Exclusion restriction.
3. Independence conditional on controls where required.
4. Monotonicity when the interpretation depends on a LATE-style compliance story.

## Diagnostics Required
1. First-stage strength.
2. Endogeneity testing where applicable.
3. Overidentification diagnostics when overidentified.
4. Weak-instrument assessment.

## Robustness Required
1. Compare OLS and IV.
2. Sensitivity to alternative instrument sets.
3. Weak-instrument-robust inference when needed.
4. Use LIML or control-function variants only when they fit the design better than 2SLS.

## Estimator Choices
1. 2SLS is the default workhorse.
2. LIML or other weak-IV-robust estimators when instruments are weak.
3. Control-function formulations when the model or software path calls for them.

## Required Stata Packages
1. `ivreg2` for 2SLS, LIML, and weak-IV work.
2. `estout` for export.

## Implementation Support Defaults
1. `formal_default_language`: `stata`
2. `r`: `full`
3. `python`: `conditional`

## Implementation Support Trigger
1. Use `econometrics-stata` for Stata implementation, first-stage diagnostics, and weak-IV checks.

Deep Reference: ../deep/iv-reference.md
