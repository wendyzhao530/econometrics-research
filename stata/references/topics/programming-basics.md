# Stata Programming Basics

## Scope
Use this file for core Stata programming constructs only: macros, loops, simple programs, and returned results. It does not define project structure, file layout, logs, or formal output rules.

## Local and Global Macros

### Local Macros

Locals are the default macro tool. Referenced with backtick-quote: `` `name' ``.

```stata
local filename "mydata.dta"
use "`filename'", clear

local n = 100
display "Sample size: `n'"

local demog_vars "age gender education income"
summarize `demog_vars'
```

**Extended macro functions:**

```stata
local price_label : variable label price
local foreign_vallabel : value label foreign
local count : word count `mylist'
local third : word 3 of `mylist'
```

### Global Macros

Globals persist throughout the session. Prefer locals unless the value truly needs wider scope.

```stata
global controls "age gender education income"
regress outcome treatment $controls
```

## Loops

### foreach Loop

```stata
foreach var of varlist price mpg weight {
    quietly summarize `var'
    display "`var': mean = " r(mean)
}

foreach country in "USA" "Canada" "Mexico" {
    count if country == "`country'"
}

local outcomes "income health education"
foreach outcome of local outcomes {
    regress `outcome' `controls'
    estimates store model_`outcome'
}
```

### forvalues Loop

```stata
forvalues i = 1/5 {
    display "Iteration `i'"
}

forvalues year = 2015/2022 {
    count if year == `year'
}
```

## Simple Programs

```stata
program define mysumm
    version 17
    syntax varlist [if] [in]
    marksample touse
    foreach var of local varlist {
        quietly summarize `var' if `touse'
        display as text "`var': " as result %9.2f r(mean) ///
            " (SD: " %9.2f r(sd) ")"
    }
end
```

## Common Pitfalls
1. Prefer locals to globals unless wider scope is required.
2. Use `syntax` and `marksample` when a helper program needs predictable inputs.
3. Inspect returned results immediately after the command that produced them.
4. Use `capture` sparingly and always check `_rc` when failures matter.
