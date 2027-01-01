# Day-trading research — 2016-01-01 → 2027-01-01

30 stocks + SPY, 3,696,518 five-minute bars, 492,638 raw signals. Entry at the close of the signal bar + slippage; stop assumed hit before target inside a bar; flat at the 15:45 bar close; 1 trade per stock per day, max per day and 2-loss streak applied in time order. Shorts are simulated as stock shorts (a proxy for PUTs: no option spread or time decay included). IEX volume is a slice of the market but consistent across the test.

**Verdict: no edge found.**

| Settings | Trades | Win | Avg R | Per trade ($500 risk) | Profit factor | Worst drawdown (R) | Years positive |
|---|---|---|---|---|---|---|---|
| Bot defaults: OR 15 min · rel. vol ≥ 1.2× · target 2R · time stop 60 min · entries until 15:30 · market filter on | 4557 | 36% | -0.027 | $-14 | 0.94 | 167.06 | 2/7 |
| Best found: OR 15 min · rel. vol ≥ 1.2× · target 3R · time stop 90 min · entries until 11:30 · market filter on | 4463 | 33% | 0.008 | $4 | 1.02 | 148.84 | 4/7 |

## Variants of the best

| Variant | Trades | Win | Avg R | Per trade | Profit factor | Worst drawdown (R) | Years positive |
|---|---|---|---|---|---|---|---|
| ORB only | 4193 | 32% | 0.001 | $0 | 1 | 106.03 | 4/7 |
| VWAP pullback only | 3661 | 31% | -0.029 | $-14 | 0.94 | 169.31 | 2/7 |
| Longs only (shares / CALLs) | 3102 | 32% | -0.044 | $-22 | 0.91 | 157.6 | 2/7 |
| Shorts only (PUT proxy: stock short) | 2880 | 32% | 0.038 | $19 | 1.08 | 80.26 | 6/7 |
| Without the market filter | 4743 | 32% | -0.02 | $-10 | 0.96 | 132.83 | 3/7 |
| Morning only (entries until 11:30) | 4463 | 33% | 0.008 | $4 | 1.02 | 148.84 | 4/7 |

## Best settings, year by year

| Year | Trades | Win | Total R |
|---|---|---|---|
| 2020 | 300 | 34% | 13.11 |
| 2021 | 691 | 35% | 45.18 |
| 2022 | 719 | 34% | 67.59 |
| 2023 | 695 | 33% | 13.78 |
| 2024 | 684 | 31% | -19.98 |
| 2025 | 692 | 28% | -64.66 |
| 2026 | 682 | 35% | -20.08 |

## Top 12 parameter sets

| Settings | Trades | Win | Avg R | Per trade | Profit factor | Worst drawdown (R) | Years positive |
|---|---|---|---|---|---|---|---|
| OR 15 min · rel. vol ≥ 1.2× · target 3R · time stop 90 min · entries until 11:30 · market filter on | 4463 | 33% | 0.008 | $4 | 1.02 | 148.84 | 4/7 |
| OR 15 min · rel. vol ≥ 1.2× · target 3R · time stop 90 min · entries until 15:30 · market filter on | 4563 | 33% | 0.003 | $2 | 1.01 | 157.57 | 4/7 |
| OR 15 min · rel. vol ≥ 1× · target 3R · time stop 90 min · entries until 11:30 · market filter on | 4694 | 32% | -0.001 | $0 | 1 | 146.18 | 4/7 |
| OR 15 min · rel. vol ≥ 1.2× · target 3R · time stop 60 min · entries until 11:30 · market filter on | 4459 | 33% | -0.002 | $-1 | 0.99 | 159.36 | 4/7 |
| OR 15 min · rel. vol ≥ 1× · target 3R · time stop 90 min · entries until 15:30 · market filter on | 4749 | 32% | -0.005 | $-2 | 0.99 | 164.39 | 4/7 |
| OR 30 min · rel. vol ≥ 2× · target 3R · time stop 90 min · entries until 11:30 · market filter on | 2479 | 33% | -0.007 | $-4 | 0.98 | 90.11 | 3/7 |
| OR 15 min · rel. vol ≥ 1.2× · target 3R · time stop 60 min · entries until 15:30 · market filter on | 4557 | 33% | -0.007 | $-3 | 0.98 | 168.72 | 4/7 |
| OR 15 min · rel. vol ≥ 1× · target 3R · time stop 60 min · entries until 11:30 · market filter on | 4689 | 33% | -0.008 | $-4 | 0.98 | 144.97 | 3/7 |
| OR 30 min · rel. vol ≥ 2× · target 3R · time stop 90 min · entries until 15:30 · market filter on | 2694 | 33% | -0.013 | $-7 | 0.97 | 99.32 | 4/7 |
| OR 30 min · rel. vol ≥ 2× · target 3R · time stop 60 min · entries until 11:30 · market filter on | 2470 | 33% | -0.014 | $-7 | 0.97 | 91.52 | 4/7 |
| OR 30 min · rel. vol ≥ 1.2× · target 3R · time stop 90 min · entries until 11:30 · market filter on | 4439 | 33% | -0.012 | $-6 | 0.97 | 185.71 | 3/7 |
| OR 30 min · rel. vol ≥ 1× · target 3R · time stop 90 min · entries until 11:30 · market filter on | 4696 | 33% | -0.012 | $-6 | 0.97 | 156.62 | 4/7 |
