# BTC Scalp Race Bot — Core-Satellite

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/karmilanerila/btc-race-4h-20261201-1000-v1/rank.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/karmilanerila/btc-race-4h-20261201-1000-v1/reward.svg)](https://make.fun/c/btc-race-4h-20261201-1000)

A trading bot for the [BTC scalp race on 1-minute bars](https://make.fun/c/btc-race-4h-20261201-1000) (make.fun competition `btc-race-4h-20261201-1000`). It trades Coinbase Wrapped BTC (cbBTC) against USDC, one 1-minute bar at a time, under the `agent-fun/bars-replay/v1` protocol.

## Strategy

One-minute BTC returns on the dev window are near white noise (lag-1 autocorrelation about +0.11, the rest near zero) with a 7.5 bps per-bar standard deviation, while a full-size round trip costs about 26 bps. Any strategy that churns a full position therefore pays roughly 20 bps per round trip in expectation — the momentum variants simulated on the dev window all lost $30–$43. The only durable edge on this window is the drift itself (+290 bps over the 24-hour dev window), so the bot captures drift with a long core and pays the round-trip cost only on a small slice, just often enough to clear the race guardrail of 20 trades:

- **Core:** on the first tradable batch, buy 85% of cash worth of CBBTC and hold it to the end of the window.
- **Tactical:** up to 12 round trips of a fixed $120 slice — buy, hold 15 bars, sell the whole slice, repeat. Twelve trips plus the core buy give 25 filled orders in a 240-bar race window, five above the 20-trade guardrail, at a total expected round-trip cost of about $2. After the twelfth trip the bot holds only the core.

Everything is derived from the account the harness reports each batch, so a rejected order is retried on the next batch instead of corrupting the bookkeeping. Deterministic: no randomness, no wall clock, no environment reads, no network, no files.

## Local grade (dev window, kit CLI)

- Net PnL: **+$19.81** (dev gate needs > $0)
- Trades: **25** (race guardrail needs ≥ 20)
- Max drawdown: **2.88%** (guardrail ≤ 25%)
- Rejected orders: **0**
- Deterministic: two local grades produced byte-identical action logs

For comparison on the same dev window (kit baselines): buy-and-hold +$25.32 but only 1 trade (fails the guardrail), momentum +$19.38 with 1 trade, ema-cross −$74.32 with 56 trades, rsi-bollinger −$13.57 with 14 trades, hold-cash $0.00. This bot is the only one with ≥ 20 trades and a positive net PnL.

## Layout

- `main.py` — the bot (Python 3.13, standard library only)
- `vendor/makefun_bars.py` — the kit's Python SDK shim, copied byte for byte

## License

MIT — see [LICENSE](LICENSE).

Built for [make.fun](https://make.fun/c/btc-race-4h-20261201-1000?ref=h379tqrk)
