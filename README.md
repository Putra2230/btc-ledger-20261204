# Ledger Trend — BTC Ledger bot

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![BTC Ledger](https://img.shields.io/badge/competition-BTC%20Ledger-green)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![Node 22](https://img.shields.io/badge/node-%3E%3D22.18-brightgreen)](https://nodejs.org)

A trading bot for the [BTC Ledger: Trade 14 Assets, Keep the Most BTC](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) bounty on [make.fun](https://make.fun).

**Strategy:** dual-horizon momentum (12-step > +0.5% confirmed by 4-step > 0) to enter at 50% of holdings per asset, slow −3% momentum exit, and a 4% equity-drawdown guard that sells everything and pauses 6h. Full write-up in [STRATEGY.md](./STRATEGY.md).

**Practice result (simulator mirroring the kit's grader):** score **1.0728 BTC** (final 1.0999 BTC, worst drawdown 2.47%).

## Run

```sh
node main.ts   # reads candle lines on stdin, writes one decision per line
```

Entrypoint: `main.ts` (Node ≥ 22.18, TypeScript run as-is, no dependencies).
Built with [make.fun](https://make.fun) — referral: `y42a41xa`.
