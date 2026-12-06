# Kestrel AI Scanner (public market-data prototype)

A responsive, read-only market scanner prototype for Deriv public market data. It provides a candlestick chart, EMA/RSI/MACD confluence rating, BUY/SELL/WAIT labels, indicative levels, and a CSV signal journal.

## Run it

Host the files on an HTTPS website (for example, Vercel), then open the site in a modern browser. The scanner connects to Deriv's public market-data WebSocket endpoint and does not require an App ID or account login.

Press **Connect**, choose a market and timeframe, then press **Scan Market**.

## Current scope and limitations

- Public market data only; no account authentication, balance access, or account-specific data.
- No order execution, no automatic trading, no account login, no password or API-token collection.
- Signals use a transparent, basic EMA/RSI/MACD ruleset. The 0–100 score is a confluence score, not a statistically calibrated probability or a claim of profitability.
- MT5 execution is manual. Confirm instrument naming, quote, spread, and contract specifications independently in MT5.
- Pocket Option is analysis-only. This prototype does not connect to Pocket Option or read OTC prices. Do not use Deriv prices as a substitute for Pocket Option OTC quotes.
- Automatic mode automates analysis and alerts only. It never places trades. Mobile browsers may suspend timers when backgrounded or when battery saver is active.

## Security

This build uses Deriv's public market-data endpoint. It does not ask for or store a Deriv password, account token, or trading credentials. Never paste those secrets into the scanner or share them in chat.

## Disclaimer

For educational/testing purposes only; not financial advice. Trading leveraged CFDs and short-expiry binary options can result in rapid loss of capital. Signals are experimental and do not guarantee outcomes.
