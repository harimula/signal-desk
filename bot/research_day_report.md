# Day-trading research — 2016-01-01 → 2026-12-01

30 stocks + SPY, 3,644,122 five-minute bars, 485,833 raw signals. Entry at the close of the signal bar + slippage; stop assumed hit before target inside a bar; flat at the 15:45 bar close; 1 trade per stock per day, max per day and 2-loss streak applied in time order. Shorts are simulated as stock shorts (a proxy for PUTs: no option spread or time decay included). IEX volume is a slice of the market but consistent across the test.

**Verdict: no edge found.**

| Settings | Trades | Win | Avg R | Per trade ($500 risk) | Profit factor | Worst drawdown (R) | Years positive |
|---|---|---|---|---|---|---|---|
| Bot defaults: OR 15 min · rel. vol ≥ 1.2× · target 2R · time stop 60 min · entries until 15:30 · market filter on | 4507 | 36% | -0.026 | $-13 | 0.94 | 167.06 | 3/7 |
| Best found: OR 15 min · rel. vol ≥ 1.2× · target 3R · time stop 90 min · entries until 11:30 · market filter on | 4413 | 33% | 0.007 | $4 | 1.02 | 148.84 | 4/7 |

## Variants of the best

| Variant | Trades | Win | Avg R | Per trade | Profit factor | Worst drawdown (R) | Years positive |
|---|---|---|---|---|---|---|---|
| ORB only | 4146 | 32% | 0.001 | $0 | 1 | 105.47 | 4/7 |
| VWAP pullback only | 3614 | 32% | -0.029 | $-15 | 0.94 | 168.27 | 2/7 |
| Longs only (shares / CALLs) | 3065 | 32% | -0.041 | $-21 | 0.92 | 147.14 | 1/7 |
| Shorts only (PUT proxy: stock short) | 2845 | 32% | 0.038 | $19 | 1.08 | 80.26 | 6/7 |
| Without the market filter | 4689 | 32% | -0.017 | $-9 | 0.96 | 134.92 | 3/7 |
| Morning only (entries until 11:30) | 4413 | 33% | 0.007 | $4 | 1.02 | 148.84 | 4/7 |

## Best settings, year by year

| Year | Trades | Win | Total R |
|---|---|---|---|
| 2020 | 300 | 34% | 13.11 |
| 2021 | 691 | 35% | 41.97 |
| 2022 | 719 | 34% | 65.31 |
| 2023 | 695 | 33% | 13.78 |
| 2024 | 684 | 31% | -19.98 |
| 2025 | 692 | 28% | -64.66 |
| 2026 | 632 | 35% | -17 |

## Top 12 parameter sets

| Settings | Trades | Win | Avg R | Per trade | Profit factor | Worst drawdown (R) | Years positive |
|---|---|---|---|---|---|---|---|
| OR 15 min · rel. vol ≥ 1.2× · target 3R · time stop 90 min · entries until 11:30 · market filter on | 4413 | 33% | 0.007 | $4 | 1.02 | 148.84 | 4/7 |
| OR 15 min · rel. vol ≥ 1.2× · target 3R · time stop 90 min · entries until 15:30 · market filter on | 4513 | 32% | 0.003 | $1 | 1.01 | 157.57 | 4/7 |
| OR 15 min · rel. vol ≥ 1× · target 3R · time stop 90 min · entries until 11:30 · market filter on | 4636 | 32% | 0.002 | $1 | 1 | 137.23 | 4/7 |
| OR 15 min · rel. vol ≥ 1.2× · target 3R · time stop 60 min · entries until 11:30 · market filter on | 4409 | 33% | -0.002 | $-1 | 0.99 | 159.36 | 4/7 |
| OR 15 min · rel. vol ≥ 1× · target 3R · time stop 90 min · entries until 15:30 · market filter on | 4690 | 32% | -0.002 | $-1 | 1 | 155.44 | 4/7 |
| OR 15 min · rel. vol ≥ 1× · target 3R · time stop 60 min · entries until 11:30 · market filter on | 4631 | 33% | -0.005 | $-2 | 0.99 | 138.04 | 3/7 |
| OR 30 min · rel. vol ≥ 2× · target 3R · time stop 90 min · entries until 11:30 · market filter on | 2448 | 33% | -0.008 | $-4 | 0.98 | 88.03 | 3/7 |
| OR 15 min · rel. vol ≥ 1.2× · target 3R · time stop 60 min · entries until 15:30 · market filter on | 4507 | 33% | -0.007 | $-3 | 0.98 | 168.72 | 4/7 |
| OR 30 min · rel. vol ≥ 1× · target 3R · time stop 90 min · entries until 11:30 · market filter on | 4638 | 33% | -0.01 | $-5 | 0.98 | 146.15 | 4/7 |
| OR 15 min · rel. vol ≥ 1× · target 3R · time stop 60 min · entries until 15:30 · market filter on | 4683 | 33% | -0.01 | $-5 | 0.98 | 157.14 | 3/7 |
| OR 30 min · rel. vol ≥ 2× · target 3R · time stop 60 min · entries until 11:30 · market filter on | 2439 | 33% | -0.015 | $-7 | 0.97 | 91.52 | 4/7 |
| OR 30 min · rel. vol ≥ 2× · target 3R · time stop 90 min · entries until 15:30 · market filter on | 2662 | 33% | -0.015 | $-8 | 0.97 | 99.32 | 3/7 |
