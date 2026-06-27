# Method Package Map

This file is a handoff map only. `analysis-methods` chooses the method family; `econometrics-stata` uses this map as a fallback anticipation of support shape when `method_selection_result.required_stata_packages` is absent or incomplete.

| Family | Expected packages | Primary topic files | Caveat |
|---|---|---|---|
| `ols` | `reghdfe`, `estout` | `references/topics/linear-regression.md`, `references/topics/data-management.md` | Baseline regression support only; do not upgrade the causal claim. |
| `panel` | `reghdfe`, `xtabond2`, `estout` | `references/topics/panel-data.md`, `references/topics/linear-regression.md`, `references/topics/data-management.md` | FE/RE and dynamic-panel coding only; DID family choice stays upstream in `analysis-methods`. |
| `iv` | `ivreg2`, `estout` | `references/topics/linear-regression.md`, `references/topics/gmm-estimation.md`, `references/topics/data-management.md` | Weak-IV and first-stage work stay in the support layer; diagnostics are handled as support tasks, not package IDs. |
| `did` | `reghdfe`, `did`, `estout` | `references/topics/difference-in-differences.md`, `references/topics/panel-data.md`, `references/topics/linear-regression.md` | Event-time coding stays in the support layer; estimator choice stays upstream in `analysis-methods`. |
| `rdd` | `rdrobust`, `binsreg`, `nprobust` | `references/topics/regression-discontinuity.md`, `references/topics/nonparametric-methods.md`, `references/topics/data-management.md` | Local bandwidth and density-test coding only. |
| `synthetic_control` | `synth`, `estout` | `references/topics/treatment-effects.md`, `references/topics/panel-data.md`, `references/topics/data-management.md` | Single or few-treated-unit workflow; do not use as a DID substitute. |
| `ml_causal` | `estout` | `references/topics/machine-learning.md`, `references/topics/treatment-effects.md`, `references/topics/sample-selection.md` | Provisional handoff only; there is no direct restored ML-causal package surface. |
| `time_series` | `estout` | `references/topics/time-series.md`, `references/topics/date-time-functions.md`, `references/topics/data-management.md` | Core series estimation is mostly built-in Stata. |
| `stats` | `estout` | `references/topics/descriptive-statistics.md`, `references/topics/data-management.md` | Descriptives only; no causal interpretation. |
| `selection_on_observables` | `psmatch2`, `estout` | `references/topics/matching-methods.md`, `references/topics/sample-selection.md`, `references/topics/treatment-effects.md` | Overlap, matching, and weighting support only; diagnostics stay in the trigger/caveat layer. |
