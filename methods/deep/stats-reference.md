# Descriptive Statistics — Bridge Reference

Use this file for the descriptive-statistics layer only:
- Summary statistics tables
- Treatment/control balance tables
- Correlation matrices
- Missing-data summaries
- Panel sample description fields such as `N`, `T`, and total observations

## Summary Statistics Table

```python
import pandas as pd

desc = df[['income', 'age', 'education', 'hours_worked']].describe().T
desc = desc[['count', 'mean', 'std', 'min', '25%', '50%', '75%', 'max']]
desc.columns = ['N', 'Mean', 'SD', 'Min', 'P25', 'Median', 'P75', 'Max']
print(desc.round(3).to_string())
```

```r
library(modelsummary)
datasummary(income + age + education + hours_worked ~
            N + Mean + SD + Min + Median + Max,
            data = df)
```

```stata
estpost summarize income age education hours_worked, detail
# export to the downstream table format used by the project
esttab, cells("count mean(fmt(3)) sd(fmt(3)) min max") ///
    nomtitle nonumber label replace
```

## Balance and Correlation

```r
library(cobalt)
bal.tab(treatment ~ income + age + education + female,
        data = df, thresholds = c(m = 0.25))
```

```stata
iebaltab income age education female, grpvar(treatment) ///
    save(<balance-export>) replace rowvarlabel ///
    pttest starsnoadd normdiff
```

```stata
pwcorr income age education hours_worked, star(0.05) sig
```

## Missing Data

```stata
misstable summarize
misstable patterns
```

```r
library(naniar)
miss_var_summary(df)
```

## Reporting Notes

- Report means, standard deviations, and sample sizes for the analysis sample.
- If treatment/control data are present, include balance diagnostics rather than only raw means.
- If panel data are involved, note unit count, time periods, and total observations.
