# Package Management

## Scope
Use this file for package install, lookup, update, and debug guidance only. It does not define project structure, logs, output paths, or formal reporting tools.

## Core Commands

```stata
ssc install reghdfe
net install rdrobust, from("https://raw.githubusercontent.com/rdpackages/rdrobust/master/stata")
which reghdfe
help reghdfe
adoupdate
ado dir
```

## Minimal Debug Flow

```stata
capture which reghdfe
if _rc {
    ssc install reghdfe
}

which reghdfe
help reghdfe
```

## Common Advice
1. Install only the packages that match `method_selection_result.required_stata_packages` when that field is present.
2. Prefer `which`, `help`, and `adoupdate` before guessing package state.
3. Keep install guidance narrow to the concrete Stata package problem.
