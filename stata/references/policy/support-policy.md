# Support Policy

## Support-Only Contract
1. `econometrics-stata` is support-only and must not do method routing.
2. `analysis-methods` owns method selection; this skill only consumes a decided `method_selection_result` plus an `implementation_support_request`.
3. If `method_selection_result` is absent, partial, or disputed, `econometrics-stata` must stop and hand control back to `analysis-methods`. It must not infer, reconstruct, or repair routing.
4. It may answer Stata syntax, package, estimator, diagnostics, plotting, and batch-execution questions only within that bounded context.
5. It must return control to the caller after the support issue is resolved.
6. `method_selection_result.required_stata_packages` is the authoritative package source when present; `method-package-map.md` is only a fallback anticipation map, and request-local context must not override the decided method context.
7. Legacy `code_support_request` input remains accepted for backward compatibility, but it does not change the preferred downstream contract.

## Active Corpus Rule
1. Use `references/policy/activation-matrix.md` to decide which materials are active.
2. Prefer one topic file plus one package file over broad reference loading.

## Boundary Rule
1. Support guidance must stay inside pure Stata and must not introduce non-Stata workflows.

## Batch Execution
1. Prefer non-interactive batch execution for reproducible analysis.
2. Keep `.log`, `.smcl`, and similar artifacts in a dedicated temp or log folder within the project.
3. Use package installation guidance from the activation policy rather than ad hoc commands copied from the web.
