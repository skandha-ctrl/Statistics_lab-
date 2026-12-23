# Lab 8 — Observations: Time Series Analysis — Decomposition, Smoothing & ARIMA

## 1. Additive Time Series Decomposition
- Decomposing the series into Trend, Seasonal, and Residual components reveals a clear upward trend ranging from **$106.23$ to $152.61$**.
- A strong repeating seasonal pattern is present (seasonal minimum $= -20.69$), while the remaining irregular residual component has a relatively small standard deviation of **$3.7521$**, indicating that trend and seasonality explain most of the series variation.

## 2. Moving Average vs. Holt-Winters Exponential Smoothing
- Simple Moving Averages (SMA) show increasing lag and error as the window widens on a trending, seasonal series:
  - **MA(3):** $\text{RMSE} = 7.8077$
  - **MA(6):** $\text{RMSE} = 14.5240$
  - **MA(12):** $\text{RMSE} = 14.5975$
- **Holt-Winters Additive Exponential Smoothing** achieves a much lower **$\text{RMSE} = 4.0972$**, outperforming all moving-average windows because it explicitly models both the linear trend and the additive seasonal cycle.

## 3. Stationarity Testing (Augmented Dickey-Fuller Test)
- **Original series:** $\text{ADF} = 1.5265$, $p = 0.9976$ $\implies$ **Non-stationary** (fail to reject the unit-root null hypothesis), consistent with the upward trend.
- **First-differenced series:** $\text{ADF} = -8.6544$, $p < 0.0001$ $\implies$ **Stationary** (reject $H_0$), confirming that an integration order of $d = 1$ is appropriate for ARIMA modeling.

## 4. ARIMA Modeling & Forecasting Performance
- Fitting the ARIMA model on the differenced series yields **$\text{AIC} = 307.3881$** and **$\text{BIC} = 316.6389$**.
- Forecast evaluation on the test set produces **$\text{RMSE} = 4.4580$** and **$\text{MAPE} = 2.48\%$**, demonstrating high forecasting accuracy (under $3\%$ mean percentage error), though Holt-Winters Additive ($\text{RMSE} = 4.0972$) edges it out slightly on this strongly seasonal series.

## 5. Overall Takeaway
- Checking stationarity via the ADF test and removing trend through differencing ($d = 1$) is essential before fitting ARIMA models, and methods that explicitly capture trend and seasonality (like Holt-Winters) significantly outperform simple moving averages.
