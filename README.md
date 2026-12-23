# Robert Andrew Stevenson

Data Scientist | Forecasting and Time Series | Licensed Professional Engineer

Data scientist and licensed Professional Engineer with eight years of mechanical design experience on cross-functional teams. For 7+ years, I have worked independently, building an end-to-end data collection pipeline and ML forecasting system for financial time series. The system's strategies are deployed to a live environment and run 24/7 with risk limits and remote monitoring. The emphasis throughout has been leakage prevention, out-of-sample validation, forecast calibration, and reproducibility between research and deployment.

## Public work

- [bitcoin-volatility-forecast](https://github.com/RAStevenson/bitcoin-volatility-forecast)
  forecasts Bitcoin's volatility for the next 24 hours, every day, with
  eight models from a persistence baseline to an N-HiTS neural network.
  Each forecast is a five-quantile band, committed to git before its
  outcome by design and scored against what happened.

- [ab-testing-framework](https://github.com/RAStevenson/ab-testing-framework)
  reads an exported A/B test file, one row per user, and prints a readout
  that puts the data checks before the results. It corrects the primary
  metric's p-values across treatments with Holm, applies CUPED where a
  pre-experiment column exists, and monitors a run still going, day by day,
  against its planned size. That monitoring, which neither statsmodels nor
  scipy offers, uses Lan-DeMets alpha spending. The readout is demonstrated
  on the Hillstrom email experiment.

- [survival-analysis-pipeline](https://github.com/RAStevenson/survival-analysis-pipeline)
  fits and evaluates any right-censored duration dataset. It fits an XGBoost
  accelerated-failure-time model against a Cox proportional hazards baseline
  on temporal folds and generates a report. Validated on synthetic data with
  a known answer, then demonstrated on Chicago business licenses and the
  flchain clinical cohort.

- [crypto-sql-warehouse](https://github.com/RAStevenson/crypto-sql-warehouse)
  is a PostgreSQL warehouse for crypto market data from the Coinbase API,
  holding up to five timeframes with history back to 2020. It has an
  append-only raw layer with a request log, a constraint-checked core, marts
  built and tested with DBT, and an idempotent watermark-based loader.

## Contact

[LinkedIn](https://www.linkedin.com/in/robert-andrew-stevenson-pe-b7537a149/) | Edmond, Oklahoma
