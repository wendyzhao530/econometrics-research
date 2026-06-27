# implementation-support-request

Downstream implementation handoff consumed by `econometrics-stata`.

```yaml
implementation_support_request:
  language: stata
  request_mode: formal_default | pedagogy
  concrete_problem: ""
  output_adapter_needed: true | false
  local_context: []
```

Notes:
1. This contract is downstream implementation context, not part of method selection.
2. `request_mode: formal_default` means the standard Stata implementation path.
3. `request_mode: pedagogy` means the user wants step-by-step teaching alongside the code.
