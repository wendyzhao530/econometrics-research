# Selection on Observables — Detailed Reference

This bridge collects the matching and sensitivity material extracted from the legacy IV reference. It is intentionally limited to selection-on-observables content.

## PSM: Balance Diagnostics

### Standardized Mean Differences (SMD)

After matching, all covariates should have |SMD| < 0.1.

```python
def smd(treated, control):
    return (treated.mean() - control.mean()) / \
           np.sqrt((treated.var() + control.var()) / 2)

for col in covariates:
    smd_before = smd(df[df.treatment==1][col], df[df.treatment==0][col])
    smd_after  = smd(matched_treated[col], matched_control[col])
    print(f"{col}: before={smd_before:.3f}, after={smd_after:.3f}")
```

```r
# Love plot
library(cobalt)
love.plot(match_out, binary = "std", thresholds = c(m = .1))
```

## Weighting and Doubly Robust Bridge

Matching is one selection-on-observables route, but the same design family also includes inverse probability weighting, overlap weighting, and doubly robust / AIPW estimators. These methods estimate treatment effects by reweighting or augmenting outcomes using the propensity score and outcome model together, with overlap-focused variants emphasizing units where treated and control support is strongest.

```r
# High-level illustration only
# IPW: weight by inverse propensity
# overlap weighting: emphasize common support
# AIPW / doubly robust: combine outcome model + propensity model
```

## Common Support Trimming

```python
# Trim observations outside common support
p_min = max(df[df.treatment==1]['pscore'].min(),
            df[df.treatment==0]['pscore'].min())
p_max = min(df[df.treatment==1]['pscore'].max(),
            df[df.treatment==0]['pscore'].max())
df_trimmed = df[(df['pscore'] >= p_min) & (df['pscore'] <= p_max)]
```

## Sensitivity Analysis for PSM (Rosenbaum Bounds)

Tests how strongly hidden bias would need to be to overturn results.

```r
library(rbounds)
psens(y_treated, y_matched_control, Gamma = 2, GammaInc = 0.1)
# Report: Gamma at which inference changes
```
