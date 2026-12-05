# STRATEGY.md — Ledger Trend (BTC Ledger)

## Idea in one line

Ride confirmed uptrends in ETH/SOL/RAY against BTC, size 50% of holdings per
asset, and cut everything the moment our own equity draws down 4% from its
peak. The score is final BTC × (1 − worst drawdown), so the strategy is built
to protect the drawdown term as much as to chase the final-BTC term.

## Signals (all from the 15-minute BTC-quoted closes, nothing else)

- **Entry — dual-horizon momentum.** For an asset, compute the close momentum
  over 12 steps (3 hours) and over 4 steps (1 hour). Enter only when the
  12-step momentum is above **+0.5%** AND the 4-step momentum is still
  positive. The long window confirms a real trend; the short window confirms
  it is still intact right now. This two-horizon confirmation is what keeps
  the bot out of flat/choppy stretches: on return-shuffled practice data (no
  trend at all) it barely trades, while on the real practice window it enters
  early and rides the rally.
- **Position size — 50% of total holdings per asset.** Lines arrive in the
  order ETH, SOL, RAY, so at most two assets can be held at once (50% +
  50%); the third finds no free BTC. That is deliberate: two-asset
  diversification without over-concentration, and the largest/most liquid
  asset (ETH) gets first claim on capital.
- **Exit — slow trend break.** If the 12-step momentum falls below **−3%**,
  sell the whole position. The exit is deliberately slower than the entry
  confirmation: a 1–2% dip is normal 15-minute noise (per-step stdev
  ~0.3–0.45%); only a genuine reversal triggers an exit, so the bot does not
  whipsaw out of a trend on noise.
- **Guard — equity drawdown.** The bot tracks its own ledger exactly like
  the replay does (BTC balance, quantities, pending orders filled at the
  next candle's open, 0.3% fee), so it knows its real equity at every line.
  If equity falls more than **4%** below its peak, it sells every position
  at once, waits **24 steps (6 hours)** before re-entering, and re-bases
  the peak at the exit equity so one bad stretch cannot lock it out for the
  rest of the window. The 4% level was chosen by sweep: 2% fires on normal
  chop and destroys the rally; 3% is similar; 4% stays dormant in an
  uptrend and only fires on a real reversal.

## What it does not do

- No shorting (the market has none), no leverage, no pyramiding (one
  position per asset at a time), no trading on high/low (information only),
  no volume (always 0), no external data, no randomness. Every run on the
  same candles gives identical decisions.

## Backtest (simulator mirroring the kit's LedgerEngine, exact integers)

Practice window 2026-12-01 → 2026-12-04 (288 steps):

| case | score (BTC) |
| --- | --- |
| practice (real) | **1.0728** (final 1.0999, worst DD 2.47%, 2 trades) |
| practice played backwards (rally then decline) | 1.0383 |
| practice mirrored (bear market) | 1.0549 |
| practice returns shuffled, seeds 7/8/9 (no trend) | 0.9813 / 0.9814 / 0.9581 |

Top practice entry on the board at build time scored ~1.0520 BTC. The design
was chosen for the plateau across these cases, not for a single best number:
neighbouring parameters (40–60% size, 3–5% guard, ±0.25% entry threshold)
all score within ~0.01 of it, so the result is not a knife-edge fit.
