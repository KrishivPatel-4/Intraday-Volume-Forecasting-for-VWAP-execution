# Intraday Volume Forecasting and VWAP Execution Simulator

Forecasting 5-minute trading volume with a Kalman filter, then testing whether better forecasts give better execution of a large order against the day's VWAP.

## Motivation

A trading desk that must buy a large order spreads it across the day, buying more when the market trades more. The schedule has to be fixed before the volume is known, so it depends on forecasting the intraday volume pattern. Execution quality is measured against **VWAP** (volume-weighted average price). The gap from VWAP is called **slippage**, in basis points (1 bp = 0.01%).

## Data

- Meta (META) 5-minute OHLCV bars, from [Kaggle](https://www.kaggle.com/datasets/getdatafinance/meta-5m-ohlcv-stocks-historical-data)
- 127 trading days (26 Mar 2026 to 25 Sep 2026), 78 bars per day, no missing or zero-volume bars
- Volumes are small in absolute terms (likely a single venue or a sample), so results are reported in bps and relative terms only

## Method

1. **Exploration:** average volume by 5-minute bucket shows the U-shape (busy open and close, quiet midday).
2. **Decomposition:** log volume = daily level + intraday pattern + residual. These explain about 40%, 35% and 25% of the variance. The daily level has autocorrelation 0.58 at lag 1, and residuals within a day have lag-1 correlation 0.60.
3. **Baseline:** rolling average of the same bucket over the previous K days.
4. **Kalman filter** (after Chen, Feng and Palomar, 2016): a state-space model with a daily component and an intraday dynamic component, plus a seasonal pattern. Parameters fitted by maximum likelihood on the first 40 days, evaluated on the remaining 87 days.
5. **Execution simulator:** each day, slice a parent order using four schedules and compare the average fill price with the true VWAP:
   - **Equal:** the same amount every 5 minutes
   - **Rolling:** the average volume pattern of the last 10 days
   - **Kalman:** the filter's forecast for the rest of the day, re-planned after each bar
   - **Hybrid:** the rolling-average pattern, tilted by the Kalman filter's short-term momentum signal

## Results

**Forecast accuracy (MAPE per bucket, 87 test days)**

| Method | MAPE |
|---|---|
| Rolling average (K=10) | 0.336 |
| Kalman filter | 0.183 |

Note: the Kalman forecast uses the earlier buckets of the same day, which a live algorithm would also see.

**Execution (slippage vs true VWAP, typical absolute miss)**

| Method | Typical miss (bps) |
|---|---|
| Equal | 10.6 |
| Rolling | 6.6 |
| Kalman | 7.3 |
| Hybrid | 6.7 |

Any volume forecast beats equal slicing by roughly a third. The three forecast-based methods cannot be told apart in trade costs, because daily price movement (spread of 12 to 14 bps) is much larger than the differences between them.

**Schedule mismatch (sum of absolute differences between planned and true volume shares; lower is better)**

| Method | Mismatch |
|---|---|
| Equal | 0.377 |
| Rolling | 0.218 |
| Kalman | 0.228 |
| **Hybrid** | **0.204** |

The hybrid beats the rolling average for every window length tested:

| K (days) | Rolling | Hybrid | Difference | Std. error |
|---|---|---|---|---|
| 5 | 0.2279 | 0.2118 | -0.0161 | 0.0030 |
| 10 | 0.2182 | 0.2043 | -0.0140 | 0.0031 |
| 20 | 0.2139 | 0.2006 | -0.0134 | 0.0032 |
| 30 | 0.2147 | 0.2024 | -0.0123 | 0.0031 |

## Key findings

- The Kalman filter forecasts bucket volume far better than a rolling average, but most of that gain comes from tracking the overall busyness of the day, which barely changes how an order should be sliced.
- A Kalman filter with a seasonal pattern frozen from early data goes stale as the pattern drifts, so on its own it did not beat the rolling average for scheduling.
- The hybrid (rolling pattern for the slow part, Kalman momentum for the fast part) reduces schedule mismatch by about 6 to 7% versus the rolling average, by more than four standard errors for every K tested.
- The improvement is real but too small to detect in slippage with 87 days of price noise.

## Limitations

- One stock, six months of data
- Simulation ignores market impact and assumes fills at each bar's typical price (high + low + close) / 3
- Kalman parameters were fitted on only 40 days, and the hybrid was not re-tuned
- No special handling of outlier days (options expiry, earnings)

## Possible extensions

- Repeat on more stocks and a longer history (for example NSE data)
- Re-fit the hybrid's parameters
- Add a market-impact cost to the simulator
- Robust version that downweights spike days

## How to run

1. Open `VWAPsimulator&&volumeforecasting.ipynb` on Kaggle, with the META 5-minute dataset attached
2. Run all cells (needs numpy, pandas, scipy, matplotlib)

## Reference

Chen, R., Feng, Y., Palomar, D. (2016). *Forecasting intraday trading volume: A Kalman filter approach.* SSRN 3101695.

## Author

[Krishiv Patel]
