# method-selection-result

Method-selection contract returned by `analysis-methods`. This returns the chosen family plus the within-family estimator or design variant.

```yaml
method_selection_result:
  method_family: "" | ols | panel | iv | did | rdd | synthetic_control | ml_causal | time_series | stats | selection_on_observables
  estimator: "" | <short label>
  fallback_estimators: []
  diagnostics_required: []
  robustness_required: []
  required_stata_packages: []
  needs_stata_support: true | false
  implementation_support:
    formal_default_language: stata
    sibling_capabilities:
      r: full | conditional | unsupported
      python: full | conditional | unsupported
  ambiguities: []
```

Notes:
1. `method_family` is the coarse routing decision; blank means unresolved.
2. `estimator` names the selected estimator or design variant inside the family; blank means unresolved.
3. `fallback_estimators` is an ordered array of short string labels for acceptable alternates.
4. `diagnostics_required`, `robustness_required`, and `required_stata_packages` are ordered arrays of short string labels.
5. `required_stata_packages` and `needs_stata_support` are Stata-specific fields kept because Stata is the default implementation language for this pipeline.
6. `implementation_support.formal_default_language` is the default downstream language, currently stata.
7. `implementation_support.sibling_capabilities` reports the expected downstream support level if an explicit `econometrics-r` or `econometrics-python` handoff is ever needed.
8. Capability values are `full`, `conditional`, or `unsupported`.
9. `ambiguities` captures unresolved design questions that should be sent back to the caller.
