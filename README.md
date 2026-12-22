# TradeScope

A free, browser-based, open-source trading risk and historical analysis toolkit.

[Launch TradeScope](https://maxkilburn0-wq.github.io/TradeScope/)

## Features
- Long/short position sizing with GBP conversion, leverage and margin limits.
- Historical CSV charts with EMA20, single-session VWAP and RSI14.
- Synthetic demonstration data (not real market prices).
- Local trading journal, JSON export, win rate, profit factor, average P/L and cumulative realised P/L drawdown.
- Pre-trade planning checklist.

## Getting started
Open index.html in a modern browser or use the hosted site. No API keys or dependencies are required. CSV header: `timestamp,open,high,low,close,volume`. Use chronological, unquoted rows from one session. Journal data stays in browser local storage; export it before clearing browser data.

## Manual checks
- Default calculator: 5 units, GBP 500 exposure, GBP 10 estimated loss, GBP 20 estimated gain.
- With 5% risk and 5x leverage: 25 units, GBP 500 margin.
- Load synthetic chart and check that indicators render.
- Add journal entries +100, -40, +20: total 80, win rate 66.7%, profit factor 3, maximum drawdown 40 (GBP).

## Limitations
No live market data or broker integration. Estimates exclude fees, spread, financing, slippage and broker-specific liquidation rules. Not investment advice. Journal analytics cover realised entries only. Browser tests for new features remain pending.

## Contributing
Open an issue describing a reproducible bug or proposed feature, then submit a pull request with testing notes. Do not include private trading records or credentials.

## License
MIT (see LICENSE).
