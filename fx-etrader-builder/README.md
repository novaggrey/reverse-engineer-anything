# EA Studio

A small, client-side MetaTrader Expert Advisor source generator. It lives in this standalone folder so it can be deployed independently from the REA toolkit in the repository root.

## What it generates

- MQL4 (`.mq4`) or MQL5 (`.mq5`) source files.
- RSI threshold-cross or EMA crossover entries.
- Buy-only, sell-only, or both directions.
- Balance-based risk-per-trade sizing, required stop loss and take profit, spread filter, one open position per bot, and a magic number.
- Source preview, download, and copy to clipboard.

The browser generates the source locally. No account, server, or trading connection is used. It does not compile the source or certify strategy performance. Compile it in the matching MetaEditor and validate it on a demo account.

## Deploy

Set the Vercel project's root directory to `fx-etrader-builder`. It is a static site and needs no build command or dependencies.

