# ML Causal

## Fit
1. High-dimensional nuisance adjustment or treatment-effect heterogeneity under an already-defensible design.
2. Design-anchored causal work where ML is only handling nuisance estimation or heterogeneity summaries.

## Exclusions
1. Do not use ML methods to rescue a weak identification strategy.
2. Route back upward if the unresolved question is still basic method choice.
3. Do not treat prediction strength as identification strength.

## Assumptions
1. Identification comes from design, not from the learner alone.
2. Sample size and feature space justify ML nuisance estimation.
3. Cross-fitting or honest estimation is used where required.

## Diagnostics Required
1. Overlap or support checks.
2. Documentation of learners, tuning, and sample splitting.
3. Separation between average-effect and heterogeneity targets.
4. Keep the base design and the ML layer conceptually separate.

## Robustness Required
1. Sensitivity to learner class and tuning.
2. Stability of heterogeneity summaries.
3. Comparison with simpler benchmark estimators.
4. Compare ML output against a low-dimensional benchmark before relying on it.

## Estimator Choices
1. Double ML for average effects with many controls.
2. Causal forest or GRF for heterogeneity.
3. Post-LASSO or related selection tools for high-dimensional adjustment.

## Required Stata Packages
1. `estout`
2. `coefplot`

Provisional handoff: there is no direct restored ML-causal package surface in the active corpus; `package-management` may still come up only for install or debug support when wrappers are the concrete issue.

## Implementation Support Defaults
1. `formal_default_language`: `stata`
2. `r`: `conditional`
3. `python`: `full`

## Implementation Support Trigger
1. Use `econometrics-stata` for Stata-side wrappers, glue code, and integration of ML-causal results into Stata tables and figures. Note: core ML-causal tooling is typically stronger in R/Python ecosystems; the Stata-only pipeline should surface this caveat when the problem is ML-oriented.

Deep Reference: ../deep/ml-causal-reference.md
