# OLS

## Fit
1. Cross-sectional linear models, baseline conditional-mean estimates, reduced-form regressions, and other first-pass specifications.

## Exclusions
1. Do not use as the main causal design when endogeneity, threshold assignment, policy timing, or donor-pool counterfactual logic is first-order.
2. Do not treat OLS as causal if selection on observables is not credible.

## Assumptions
1. Linearity in parameters is a defensible approximation.
2. No perfect multicollinearity.
3. The intended interpretation is consistent with conditional exogeneity limits.
4. The error structure supports the stated standard error choice.

## Diagnostics Required
1. Robust or clustered SE choice.
2. Functional-form and residual checks.
3. Influential-observation review.

## Robustness Required
1. Alternative control sets.
2. Alternative functional forms where scale matters.
3. Outlier or clustering sensitivity.
4. Compare WLS or GLS only when the variance structure is substantively justified.

## Estimator Choices
1. Plain OLS for baseline conditional-mean fitting.
2. Robust or clustered OLS when inference needs protection against heteroskedasticity or grouping.
3. WLS or GLS only when the variance structure is part of the design story.

## Required Stata Packages
1. `reghdfe` for absorbed controls or high-dimensional FE.
2. `estout` for regression tables and export.

## Implementation Support Defaults
1. `formal_default_language`: `stata`
2. `r`: `full`
3. `python`: `full`

## Implementation Support Trigger
1. Use `econometrics-stata` for Stata implementation.
2. Typical downstream blockers here are regression syntax, variance estimation, and package choice.

Deep Reference: ../deep/ols-reference.md
