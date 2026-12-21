# Time Series Analysis and Forecasting of Life Expectancy at Birth in Egypt (1960-2024)

Course project for Time Series Analysis at Helwan National University, December 2026. Sixty-five annual observations are analysed in R: descriptive statistics, moving averages and detrending, three trend models, stationarity testing, a 2025-2027 forecast, and back-tests against a naive benchmark.

![Life expectancy at birth in Egypt, 1960 to 2024, with the 2025-2027 forecast](preview.png)

## Data

- 65 annual values of life expectancy at birth for Egypt, 1960 to 2024, from the World Bank World Development Indicators (indicator SP.DYN.LE00.IN).
- `data/egypt_life_expectancy.csv`, two columns: `year` and `life_expectancy`.

## Method

All computations are in R with dplyr, ggplot2, tseries, forecast and lmtest.

1. Descriptive statistics and year-on-year change.
2. Centered moving averages MA(3) and MA(5), then multiplicative detrending (Y divided by MA3).
3. Three trend models: linear, quadratic and exponential, compared on R squared, adjusted R squared, RMSE and MAE.
4. Backshift and difference operators, ACF plots, and Augmented Dickey-Fuller tests.
5. Forecasts for 2025 to 2027 with confidence and prediction intervals.
6. Residual diagnostics (Durbin-Watson, Shapiro-Wilk) and two back-tests against a naive forecast.

## Results

| Model | R squared | RMSE | MAE |
|---|---|---|---|
| Linear | 0.9445 | 2.0615 | 1.8028 |
| Quadratic | 0.9868 | 1.0072 | 0.7996 |
| Exponential (log scale) | 0.9267 | 2.5940 | 2.2325 |

- Life expectancy rose from 44.44 years in 1960 to 71.81 in 2024, a gain of 27.37 years, at a mean of 0.43 years a year.
- Growth is slowing. The quadratic model's negative squared term (-0.005715) means the yearly gain shrinks as the series approaches a ceiling, and the fitted curve peaks around 2032.
- The series is non-stationary: ADF p = 0.9237 on the original series, 0.1834 on the first difference, and at most 0.01 on the second, so the series needs two differences (d = 2).
- Forecasts: 71.68 (2025), 71.75 (2026) and 71.81 (2027) years, with 95% prediction intervals of 69.47 to 73.89, 69.52 to 73.98 and 69.56 to 74.05.
- COVID-19 is the only sustained fall in the series: 71.21 in 2019 down to 68.98 in 2021, back to 71.01 in 2022.

## What the diagnostics changed

- The quadratic residuals are strongly autocorrelated (Durbin-Watson 0.146), so its standard errors and prediction intervals are too optimistic. The residual waves read as the cyclical component of the series.
- In both back-tests the naive forecast wins: RMSE 1.23 over 2020-2024 and 0.87 over ten one-step tests, against 1.71 and 1.26 for the quadratic model. The COVID-19 shock is why holding the last value is hard to beat.
- The ADF test has limited power on 65 observations with outliers, so it is read together with the plots rather than on its own.

## Files

- `report/`: the full written report, with every table
- `data/egypt_life_expectancy.csv`: the series
- `figures/`: the ten figures from the report
- `preview.png`: the chart above

## Tools

R (dplyr, ggplot2, tseries, forecast, lmtest)

## Author

**Abdelrahman Magdy** [LinkedIn](https://www.linkedin.com/in/abdelrahman-magdy-dev/) · [GitHub](https://github.com/codeabdo)
