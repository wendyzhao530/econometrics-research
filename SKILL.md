---
name: econometrics-research
description: Use when a research question needs econometric method selection and, when appropriate, Stata implementation support. Runs method selection first, then hands the decided method context to the Stata implementation subflow.
---

# Econometrics Research

## Overview

This skill combines econometric method selection and Stata implementation support into one public skill.

It has two internal stages:

1. Method selection
2. Stata implementation support

The stages must stay ordered. Stata implementation consumes a decided `method_selection_result`; it must not choose or revise the method locally.

## Public Entry Rule

Expose only this public skill:

```text
econometrics-research
```

The old two-skill model maps into this package as internal subflows:

- `methods/` contains method-selection contracts, family summaries, and deep references.
- `stata/` contains Stata reference material, activation policy, packages, and topics.

## Supported Task Types

Use this skill for:

- choosing an econometric method from a research question and data structure
- producing a structured `method_selection_result`
- identifying diagnostics, robustness checks, and required Stata packages
- implementing an already-decided method in Stata
- answering Stata syntax, package, estimator, diagnostics, and batch execution questions inside a fixed method context

Do not use this skill for:

- non-econometric literature review
- non-Stata implementation workflows
- method-free generic Stata tutoring unless the user has a concrete Stata problem

## Stage 1: Method Selection

Enter method selection when:

- the user asks what method to use
- the research design is not fixed
- the user provides a research goal, treatment structure, estimand, or data structure but no decided estimator
- the downstream implementation language is not yet relevant

Consume or construct an `analysis_request`:

```yaml
analysis_request:
  analysis_stage: formal | exploratory
  artifact_scope: raw_results | diagnostics_only
  script_scope: existing_script | new_temp_script | refactor_temp_to_formal
  research_goal: ""
  treatment_structure: cross_section | panel | staggered_policy | threshold_rule | endogenous_treatment | single_treated_unit | time_series | n/a
  estimand: ATE | ATT | dynamic_effect | local_effect | elasticity | prediction | n/a
  data_structure: cross_section | panel | repeated_cross_section | time_series
```

If required fields are missing for safe routing, return `ambiguities` instead of guessing.

Read the minimum needed method references:

1. `methods/contracts/analysis-request.md`
2. `methods/contracts/method-selection-result.md`
3. `methods/contracts/implementation-support-request.md`
4. one relevant file under `methods/families/`
5. one file under `methods/deep/` only when the family summary is not enough

Return a `method_selection_result` with:

1. `method_family`
2. `estimator`
3. `fallback_estimators`
4. `diagnostics_required`
5. `robustness_required`
6. `required_stata_packages`
7. `needs_stata_support`
8. `implementation_support`
9. `ambiguities`

## Stage 2: Stata Implementation Support

Enter Stata support when:

- `method_selection_result` is present
- `method_selection_result.ambiguities` is empty
- the user asks for Stata code, packages, diagnostics, estimator commands, or batch execution
- `implementation_support.formal_default_language` is `stata`, or the user explicitly asks for Stata

Consume:

```yaml
method_selection_result:
  method_family: ols | panel | iv | did | rdd | synthetic_control | ml_causal | time_series | stats | selection_on_observables
  diagnostics_required: []
  robustness_required: []
  needs_stata_support: true
  required_stata_packages: []
  implementation_support:
    formal_default_language: stata
  ambiguities: []

implementation_support_request:
  language: stata
  request_mode: formal_default | pedagogy
  concrete_problem: ""
  output_adapter_needed: true | false
  local_context: []
```

Legacy `code_support_request` remains acceptable only when the method context is already fixed enough to populate `method_selection_result`.

If `method_selection_result` is missing or still ambiguous, return to Stage 1. Do not infer the method inside the Stata stage.

Read the minimum needed Stata references:

1. `stata/references/policy/activation-matrix.md`
2. `stata/references/policy/method-package-map.md`
3. `stata/references/policy/compatibility-rules.md`
4. `stata/references/policy/support-policy.md`
5. one relevant file under `stata/references/topics/`
6. one relevant file under `stata/references/packages/` when packages or estimator commands are involved

Prefer one topic file and one package file when a problem needs both.

## Hard Boundaries

1. Method selection owns method routing.
2. Stata support owns implementation only after method routing is complete.
3. Stata support must not override `method_selection_result.required_stata_packages`.
4. Do not auto-upgrade a method-selection answer into code unless the user asks for implementation.
5. Do not answer with R or Python implementation patterns.
6. For formal analysis, do not use `capture` to silently suppress failures.

## Stata Gotchas

1. Stata missing values sort above all numbers; guard comparisons with `!missing(...)` when needed.
2. `=` is assignment and `==` is comparison.
3. Local macros use `` `name' ``.
4. Use `bysort` unless the data is already sorted appropriately for `by`.
5. Prefer factor-variable notation such as `i.` and `c.` when the estimator supports it.
6. Inspect `_merge` after every `merge`.

## Default Output Style

For method-selection tasks:

- return the structured `method_selection_result`
- include unresolved `ambiguities` when needed
- do not write implementation code unless requested

For Stata implementation tasks:

- keep the answer narrow and code-focused
- state the assumed `method_family` and `estimator`
- include required package installation commands when relevant
- include diagnostics and robustness code only when they belong to the decided method context
