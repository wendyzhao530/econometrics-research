# Time Series

## Fit
1. Temporal dependence, stationarity, forecasting, ARIMA, VAR, VECM, or related dynamic systems.
2. Series-level dependence where lags or long-run dynamics are the main object.

## Exclusions
1. Do not use for panel treatment timing or donor-pool counterfactual designs.
2. Do not use if the problem is really cross-sectional treatment assignment.

## Assumptions
1. Stationarity or integration properties are handled correctly.
2. Lag structure is justified.
3. Structural breaks and seasonality are considered where relevant.
4. Cointegration is checked when the level series move together over time.

## Diagnostics Required
1. Unit-root or stationarity testing.
2. Residual autocorrelation checks.
3. Lag-length justification.
4. Cointegration checks when relevant.

## Robustness Required
1. Sensitivity to lags and deterministic terms.
2. Alternative differencing or transformation choices.
3. Structural-break sensitivity where plausible.
4. Forecast performance should be checked on held-out periods when forecasting is the goal.

## Estimator Choices
1. ARIMA for univariate series.
2. VAR when multiple stationary series are modeled jointly.
3. VECM when cointegration is present.

## Required Stata Packages
1. `estout`
2. `coefplot`

## Implementation Support Defaults
1. `formal_default_language`: `stata`
2. `r`: `full`
3. `python`: `full`

## Implementation Support Trigger
1. Use `econometrics-stata` for Stata implementation.
2. Common blockers are stationarity testing, model specification syntax, and plotting.

Deep Reference: ../deep/time-series-reference.md
