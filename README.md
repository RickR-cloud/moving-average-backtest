# Moving-Average Crossover Backtest (SPY)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/RickR-cloud/moving-average-backtest/blob/main/data_alt_project.ipynb)

A beginner-friendly backtest testing whether a classic **50/200-day moving-average crossover** strategy can beat simply buying and holding the S&P 500. Built in Python as a personal learning project.

**Short version:** the strategy underperformed buy-and-hold — and understanding *why* was the whole point.

---

## Objective

Test a single, well-known question: does a 50/200-day moving-average crossover strategy beat buy-and-hold on SPY (an S&P 500 ETF)?

## Method

- **Data:** Daily adjusted prices for SPY, pulled from Yahoo Finance via the `yfinance` library. Adjusted prices are used so dividends and splits don't distort returns.
- **Period:** January 2015 – December 2023 (~2,264 trading days).
- **Signal:** Hold SPY when the 50-day moving average is above the 200-day moving average; hold cash otherwise. Over the test period the strategy was invested ~70% of the time.
- **Avoiding lookahead bias:** The trading signal is shifted forward by one day. You can only act on a signal *after* you observe the closing prices that generate it, so the strategy trades on the *next* day. Skipping this step is the most common reason beginner backtests look better than reality.
- **Transaction costs:** A cost of 0.1% (10 basis points) is subtracted each time the strategy changes position, to keep the test realistic.
- **Benchmark:** Buy-and-hold SPY over the same period.

## Results

| Approach | $1 grew to |
|---|---|
| Buy & Hold | **$2.72** |
| Strategy (no costs) | $1.91 |
| Strategy (with costs) | $1.89 |

Number of trades over the full period: **9**.

![Strategy vs Buy & Hold](strategy_vs_buyhold.png)

## Conclusion

The moving-average strategy **underperformed** buy-and-hold ($1.89 vs. $2.72).

Two takeaways stood out:

1. **It wasn't a cost problem.** With only 9 trades over nine years, this is a low-turnover strategy, and transaction costs barely changed the result ($1.91 → $1.89). The underperformance is *structural*, not *frictional*.
2. **It was a timing problem.** Trend-following steps out of the market during dips. In the mostly-rising 2015–2023 market, that meant repeatedly missing recoveries. The clearest example is the 2020 COVID crash: the strategy avoided part of the drop but was slow to re-enter and missed much of the sharp rebound. This captures the core trade-off — trend-following cushions prolonged crashes but lags fast recoveries, and this period favored staying fully invested.

The goal was never to find a market-beating strategy — if a simple 50/200 crossover reliably beat the market, everyone would use it. The goal was to build an honest end-to-end backtest, avoid the classic traps, and be able to explain the result.

## Limitations

- **Single asset, single period** — only SPY over ~9 years, so results don't generalize.
- **Simplified cost model** — a flat percentage per trade, not real-world spreads or slippage.
- **Cash earns nothing** — the model assumes 0% return while in cash; in reality it would earn some interest.
- **No parameter tuning (by design)** — the conventional 50/200 windows were used rather than tuned to the data, to avoid overfitting.

## Tools

Python, pandas, yfinance, matplotlib. Built and run in Google Colab.

## How to run

1. Open the notebook in Google Colab (or Jupyter).
2. Install the data library: `!pip install yfinance`
3. Run the cells top to bottom.
