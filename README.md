# Pine Script Projects

## Trend + Pullback MTF v1

A multi-timeframe TradingView strategy (Pine Script v6). Run it on a 5-minute chart.

| Step | Rule |
|---|---|
| Trend (1H) | EMA 20 above EMA 50 for longs, below for shorts (last completed candle) |
| Pullback (15M) | Candle touches EMA 20 within 0.15% |
| Confirmation (15M) | Bullish close above the previous high, or bearish close below the previous low |
| Entry (5M) | At the close of the first 5M bar after the 15M signal completes |
| Stop | Lowest low / highest high of the last 3 completed 15M bars |
| Target | 1.5R |
| Filters | 07:00-16:00 UTC, max 2 trades per day, one position at a time |

The "Entry timeframe" input is not used by the logic; the chart timeframe sets it.

### How to use
Paste the file into TradingView's Pine Editor and add it to a 5-minute chart.

### Limitations
No commission, slippage or risk-based position sizing is set, so backtest results may look better than live trading. For learning purposes, not financial advice.
