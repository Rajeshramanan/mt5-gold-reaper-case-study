# Historical Gold Reaper backtests

Two historical MT5 Strategy Tester screenshots captured on **23 October 2026**. The source captures show **The Gold Reaper v4.6** on the XAUUSD H1 chart. These are **reference runs**, not results from my replica. The exact tester date range, tick mode, and presets aren't established by these screenshots.

| MT5 metric | Run A | Run B |
| --- | ---: | ---: |
| Initial simulated deposit | $2,500.00 | $2,500.00 |
| Net profit (simulated) | $1,241.05 | $6,194.55 |
| Profit factor | 1.58 | 1.25 |
| Total trades | 312 | 332 |
| Maximal balance drawdown | 12.80% | 54.25% |
| Maximal equity drawdown | 13.86% | 55.84% |
| Largest losing trade | −$100.04 | −$1,479.00 |

Run B reported more simulated profit, but its equity drawdown was substantially higher and its profit factor lower. The reports alone don't establish which setting caused the difference. Replica validation will need a separate matched run and comparison of order events.

### Run A

![Cropped MT5 Strategy Tester statistics for run A](run-a-results.png)

### Run B

![Cropped MT5 Strategy Tester statistics for run B](run-b-results.png)

Only the statistics panels are shown. Account details and settings were excluded. These are historical simulations, not live returns or a forecast.
