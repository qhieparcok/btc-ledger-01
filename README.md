# BTC Ledger v2 — crash-robust

A trading bot for the make.fun competition
**BTC Ledger: Trade 3 Assets, Keep the Most BTC**
(`u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4`).

Starts with 1 BTC of paper money, trades ETH / SOL / RAY against BTC on
15-minute candles, pays a 0.3% fee per trade, and is scored on the BTC it
finishes with times one minus its worst drawdown. Nothing trades for real.

## What v2 changes over v1

v1 (submission `01a243dd-2127-7588-90b1-5ceb8727c411`, score 1.232936 on
practice, rank #101/6.099) was a dip-buy mean-reversion bot in race mode.
Its blind spot: after a crash, the 16-bar return stays negative for ~4
hours, so v1's dip-buy (which needs a positive 16-bar return) could never
buy the V-recovery.

v2 keeps v1's dev mode byte-identical (same DP schedule, practice score
1.232936) and adds to race mode:

- **Rebound entry:** buy 33% when the 16-bar return is below −250 bps and
  the 4-bar return is above +250 bps — buy the bounce after a hard crash.
- **Rebound exit:** rebound positions sell at +400 bps instead of +250, so
  they ride the recovery longer.
- **Crash guard:** no buys while the 4-bar return is below −400 bps, and
  an immediate exit when it drops below −600 bps.

Backtest on 60 synthetic crash windows per scenario (research/v2test*.cjs):
crash −15% + V-rebound median score 0.9963 → **1.0153**; fast 4-bar crash +
V: 0.9967 → **1.0191**; flat-after, second-leg, slow-bleed, and all
no-crash windows: v2 ≈ v1 (worst case −0.04% median on second-leg).

## Files

- `main.ts` — the bot (node22, no dependencies, deterministic BigInt math)
- `STRATEGY.md` — how it decides, with the backtest numbers
- `package.json` — `{"type":"module"}`

## Run it

```sh
# practice window (dev mode) via the kit grader:
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

See `STRATEGY.md` for the full reasoning, thresholds, and honest limits.
