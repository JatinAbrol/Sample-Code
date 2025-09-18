# Quantitative Data Engineer – Trading Systems (C++)

## Overview
Single-file C++17 solution to process tick data into 1-minute OHLCV with rolling MA(20)/Vol(20), and to backtest a mean‑reversion strategy with risk controls and a -5% stress test.

## Build
CSV-only output:
```bash
g++ -O3 -std=gnu++17 -o qde src/main.cpp
```

## Run
```bash
./qde sample_tick_data.csv
```
Outputs:
- `bars_1min.csv`
- `pnl_curve.csv`
- Console summary with PnL, win rate, Sharpe, risk-limit info, stress PnL.

## Assumptions
- CSV header: `timestamp,symbol,price,volume`
- Timestamp format `YYYY-MM-DD HH:MM:SS`; minutes keyed by first 16 chars.
- Signal formed on close at minute *t*, executed at next minute open.
- EOD forced flat at final minute close.
- Commission 0.01% notional per trade.
- Risk: per-symbol max position 1000 shares; daily loss stop 2% of starting capital.

## Notes
- Parquet optional support was removed to keep dependencies minimal. Use the CSVs as deliverables.
- Sharpe uses minute returns with annualization `sqrt(252*390)`.
