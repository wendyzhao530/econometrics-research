# analysis-request

Canonical method-selection input consumed by `analysis-methods`.

```yaml
analysis_request:
  analysis_stage: formal | exploratory
  artifact_scope: raw_results | diagnostics_only
  script_scope: existing_script | new_temp_script | refactor_temp_to_formal
  research_goal: ""
  treatment_structure: cross_section | panel | staggered_policy | threshold_rule | endogenous_treatment | single_treated_unit | time_series | n/a
  estimand: ATE | ATT | dynamic_effect | local_effect | elasticity | prediction | n/a
  data_structure: cross_section | panel | repeated_cross_section | time_series
  selection_on_observables: none | psm | ipw_family | matching_family
  fuzzy_compliance: true | false
  treated_unit_count: one | few | many
  adoption_pattern: single_shock | staggered | repeated | n/a
  multiple_endogenous_regressors: true | false
  dynamic_panel_needed: true | false
  outcome_type: continuous | binary | count | duration
  heterogeneity_goal: none | cate | subgroup | policy_targeting
  time_series_goal: forecasting | impulse_response | cointegration | volatility | n/a
```

Notes:
1. `script_scope` is requested work intent.
2. Fields that are irrelevant to the active family may use `n/a` or be omitted instead of forcing a fake value.
3. Missing or conflicting values should surface as ambiguities, not be guessed.
