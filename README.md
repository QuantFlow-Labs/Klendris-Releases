# Klendris (Beta)

**Desktop stock chart analysis, scripting and backtesting for Windows.**

Klendris combines interactive candlestick charts, a JavaScript scripting
engine with TA-Lib indicators, multi-timeframe support/resistance analysis
and a MetaTrader-style shared-account backtester — in one native desktop
application.

> **Beta software — please read before downloading.**
> Klendris is closed-source beta software. It may contain defects, may
> lose data, and features may change between releases. It is provided
> free of charge during the beta period, without warranty. Analysis and
> backtest results are simulations based on historical data and are **not
> financial advice**.

## Download

- **Windows 10 (version 1809 or newer) / Windows 11, 64-bit**
- Installer (per-user installation, no administrator rights required):
  Current beta build:
  [`KlendrisSetup.exe` — v0.1.0-beta.1](https://github.com/QuantFlow-Labs/Klendris-Releases/releases/download/v0.1.0-beta.1/KlendrisSetup.exe)
  (or browse [all releases](https://github.com/QuantFlow-Labs/Klendris-Releases/releases)).

  > The installer is currently unsigned, so Windows SmartScreen may warn
  > ("Windows protected your PC"). Choose **More info → Run anyway** if
  > you downloaded it from this page.

## Features

- **Charts & indicators** — candlesticks with SMA/EMA/WMA and Bollinger
  Band overlays; RSI, MACD, Stochastic, ATR, ADX and CCI panels; a
  fixed-height volume strip with automatic volume-spike highlighting.
- **Support & resistance** — legacy swing/pivot zones plus an advanced
  prominence-filtered detector with per-touch ATR weighting, period
  extremes (previous day/week/month highs and lows) and touch markers.
- **Script engine** — JavaScript (`evaluate(ctx)`) with TA-Lib access,
  multi-timeframe data (`ctx.tf(...)`), backtest-safe S/R and volume-spike
  APIs, and series plotting into a dedicated Script-result chart
  (`ctx.plot` / `ctx.plotPanel`).
- **Backtesting** — one shared cash account across all symbols of a run
  (positions per symbol, partial fills when margin runs out),
  commissions/slippage/leverage, per-symbol statistics and an equity curve.
- **Screeners & data** — TWS scanner, formula screener, watchlists and
  universes; historical data is cached locally (SQLite). Live data via
  Interactive Brokers TWS / IB Gateway is optional.
- **Multi-language UI** — English, Nederlands, Deutsch and Français.

## Feedback & beta testing

Found a bug or have an idea? Beta feedback is welcome via
[GitHub Issues](https://github.com/QuantFlow-Labs/Klendris-Releases/issues)
on this repository. New beta builds are published as GitHub releases here.

## License

Klendris is closed-source beta software. See [`LICENSE`](LICENSE) for the
full terms (free use during the beta period, no redistribution, no
warranty). Third-party components remain subject to their own licenses.

---

*Klendris. QuantFlow-Labs. Not financial advice — trading involves risk
of loss.*
