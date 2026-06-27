# estout / esttab / estadd

## Overview

The `estout` package is the main Stata support surface for stored estimates and estimate metadata. In this skill, use it for estimate storage, statistic injection, and estimate inspection. Formal table structure and export policy are owned upstream.

**Main commands**
- `eststo` - store estimation results
- `esttab` - inspect stored results inside Stata
- `estadd` - add custom statistics to stored results
- `estfe` - expose absorbed fixed effects for later inspection

## Installation

```stata
ssc install estout
help esttab
help estout
help eststo
help estadd
```

## Core Patterns

### Store estimates

```stata
eststo clear
eststo m1: regress price mpg
eststo m2: regress price mpg weight
eststo m3: regress price mpg weight foreign

estimates dir
estimates replay m2
```

### Inspect estimates in Stata

```stata
esttab
esttab, se
esttab, b(3) se(3) stats(N r2)
```

### Add custom statistics

```stata
regress price mpg weight
eststo m1

summarize price if e(sample)
estadd scalar depvar_mean = r(mean)
estadd local sample_note "Baseline sample"

esttab m1, stats(N r2 depvar_mean, fmt(0 3 3))
```

### Fixed-effect inspection with reghdfe

```stata
reghdfe price mpg weight, absorb(rep78 foreign) cluster(rep78)
eststo m1

reghdfe price mpg weight length, absorb(rep78 foreign) cluster(rep78)
eststo m2

estfe m1 m2
esttab m1 m2, stats(N r2_within)
```

## Support Boundaries
1. Use this package reference for stored-estimate mechanics only.
2. Do not treat this file as authority for formal output layout, output naming, or publication templates.
3. If a question is really about formal analysis output, return control upstream.
