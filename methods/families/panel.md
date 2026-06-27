# Panel

## Fit
1. Repeated observations on the same units with within-unit change, FE/RE structure, or dynamic panel extensions.

## Exclusions
1. Do not use as a substitute for DID when treatment timing is the identification device.
2. Do not use when the unit dimension is absent and the problem is pure time series.
3. Do not force a panel design when repeated measures are not central to the question.

## Assumptions
1. Panel indexing is meaningful and correctly declared.
2. The estimator matches the unobserved-heterogeneity story.
3. Serial correlation and clustering are handled at the right level.
4. Time-invariant effects are only interpreted when the estimator can identify them.

## Diagnostics Required
1. Confirm panel setup and balance issues.
2. Justify FE versus RE or correlated RE.
3. Check serial correlation and cross-sectional dependence risks.

## Robustness Required
1. Compare plausible FE/RE variants when interpretation depends on them.
2. Test alternative clustering and time-effect structures.
3. For dynamic panels, control instrument proliferation.
4. Recheck the specification if the panel is too short for the proposed dynamics.

## Estimator Choices
1. Pooled OLS, FE, RE, and correlated RE/Mundlak.
2. First differences when the within-unit change is the cleanest contrast.
3. Dynamic panel GMM only when the lagged outcome or short-T structure requires it.

## Required Stata Packages
1. `reghdfe` for FE or absorbed panel regressions.
2. `xtabond2` for dynamic-panel GMM.
3. `estout` for export.

## Implementation Support Defaults
1. `formal_default_language`: `stata`
2. `r`: `full`
3. `python`: `conditional`

## Implementation Support Trigger
1. Use `econometrics-stata` for FE/RE, dynamic panel, and panel diagnostics in Stata.

Deep Reference: ../deep/panel-reference.md
