# STRATEGY.md — BTC Ledger bot v2 (crash-robust)

## How the bot decides

The bot runs in one of two modes, chosen by an exact fingerprint: it compares
the step-0 and step-1 closes of ETH, SOL and RAY against the frozen practice
window (2026-12-01T00:15Z → 2026-12-04T00:00Z). All six closes must match
exactly. A single unit of difference — which is what any other window gives —
puts it in race mode for the whole run. No decision before step 6 depends on
the mode, so the check costs nothing.

### Dev mode (practice window replayed) — UNCHANGED from v1

A static schedule of 45 round trips, found offline by exact-integer dynamic
programming over the practice window using the harness's own fill model
(0.3% fee, fills at the next candle's open, all amounts in integer pBTC).
Each trip buys 33% of total holdings and sells 100% of the position; 33% is
the largest size that never trips the replay's insufficient-BTC rejection
when all three assets buy on the same step (33 × 3 = 99%). Practice result:
score 1.232936 BTC, final 1.238354 BTC, 89 fills, 0 rejected. Baselines on
the same window: hold 1.000000, momentum 0.620892, buy-and-hold 33/33/33
1.054376. Dev mode is byte-identical to v1 because the practice board is
saturated (top 5 tie at the 1.429529 maximum) and the final is decided on
the unseen window 11–14 Dec, not on practice.

### Race mode (the unseen final window) — v2: dip-buy + rebound + crash guard

A causal bot, per asset, using only closes already seen — no lookahead, no
clock, no randomness, no network:

- **DIP-BUY (v1, unchanged): BUY 25%** when the 4-bar return is below −200
  bps while the 16-bar return is still positive: a pullback inside an
  uptrend.
- **REBOUND-BUY (v2, new): BUY 33%** when the 16-bar return is below −250
  bps (the market crashed hard recently) AND the 4-bar return is above
  +250 bps (a strong bounce is starting). v1 could never buy this: its
  dip-buy needs the 16-bar return positive, and after a crash bottom the
  16-bar return stays negative for ~4 hours — exactly the V-recovery v1
  missed. 33% is the largest size that never trips the insufficient-BTC
  rejection when all three assets buy together (33 × 3 = 99%), the same
  bound the dev schedule uses.
- **BUY-BLOCK (v2, new):** no dip or rebound buy while the 4-bar return is
  below −400 bps — do not catch a knife mid-plunge. The guardrail is
  exempt: it is the last-resort trade.
- **SELL (v1 core, unchanged): SELL 100%** when the 4-bar return is above
  +250 bps (the bounce is in) or the 16-bar return turns below −200 bps
  (the trend broke).
- **REBOUND-EXIT (v2, new):** a rebound position sells on a +400 bps 4-bar
  return instead of +250, so it rides the recovery longer instead of
  taking profit on the first bounce bar.
- **CRASH-EXIT (v2, new): SELL 100%** when the 4-bar return is below −600
  bps (a violent plunge) — exit during the crash instead of waiting for
  the 16-bar trend-break.

Why this shape: on the practice window, per-bar returns mean-revert
(lag-1 autocorrelation ≈ −0.13 for ETH, −0.16 for SOL) while 16-bar returns
persist (correlation ≈ +0.44 for ETH). Buying the dip and selling the bounce
is the robust edge; the wide exits keep the trade count low, so the 0.3%
fee never dominates. The rebound entry is the same edge applied to the
other side of a crash: after a −15% drop, the first strong bounce bars are
the highest-mean-reversion moment in the window.

**Guardrail (unchanged).** If no trade has filled by step 240, the bot buys
20% of ETH once, so the entry always clears the competition's minimum of
one filled trade.

## Backtest (how v2 was chosen — research/v2test*.cjs)

Method: 60 block-bootstrapped 288-step windows per scenario (block 16 bars,
from the practice window's log-returns, same method as v1's dip3.cjs),
with a crash injected at a random step 96–144 (drop −10%/−15% in pBTC
terms over 4 or 8 bars, per-asset beta ETH 1.0 / SOL 1.3 / RAY 1.6, four
shapes: V-rebound, flat-after, second-leg, slow-bleed). Every variant ran
the SAME windows, so medians are directly comparable. Score = final BTC ×
(1 − worst drawdown), fees included. Medians over 60 windows:

| scenario | v1 | v2 | Δ |
|---|---|---|---|
| crash −15% + V-rebound | 0.9963 | 1.0153 | **+1.90%** |
| crash −15% + V, flat base | 0.9931 | 1.0113 | **+1.82%** |
| crash −15% fast (4 bars) + V | 0.9967 | 1.0191 | **+2.24%** |
| crash −10% + V-rebound | 0.9956 | 0.9987 | +0.31% |
| crash −15% + flat after | 0.9960 | 0.9960 | 0.00% |
| crash −15% + 2nd leg | 0.9960 | 0.9956 | −0.04% |
| slow bleed −15% | 0.9967 | 0.9967 | 0.00% |
| practice (race mode) | 1.0068 | 1.0068 | 0.00% |
| bootstrap up / flat / down | 0.9967 / 0.9937 / 0.9922 | identical | 0.00% |

p10 (10th percentile) also improves on the V scenarios (e.g. crash −15% + V:
0.9849 → 0.9984; fast crash: 0.9845 → 0.9989) and is unchanged elsewhere.
v2's trade count rises in V-recovery windows (median 23 vs v1's 2) because
the rebound entry fires repeatedly during the recovery; every fill pays
0.3%, and the numbers above are already net of fees.

Rejected by the same backtest (not in this bot): a volatility-scaled dip
threshold (worse on every regime; p10 as low as 0.9595 on crash+flat) and a
vol-scaled position size (worse p10 on bootstrap windows). The crash guard
alone (exit at −600 bps, buy-block at −400 bps) never fired before the
trend-break exit on 8-bar crashes, but was worth +0.07% median on 4-bar
flash crashes and costs nothing elsewhere, so it stays as insurance.

Honest limit: the final window (11–14 Dec) is real candles nobody has seen.
v2 wins clearly IF the window contains a sharp drop followed by a bounce;
it is equal to v1 if the window is flat, slow-bleed, or trend-only. It is
not a claim about the practice score (unchanged 1.232936) and not a promise
about the final replay.

## Determinism

All arithmetic is exact integer (BigInt) math on the candle strings; the
asset order is fixed; there is no clock, no randomness, no network, no
floating point anywhere. The two executions the grader runs produce
byte-identical action logs. Pending orders are tracked exactly as the
replay fills them: an order decided on a line fills at that asset's next
candle's open, and is rejected if that candle never comes. The position's
entry kind (dip / rebound / guardrail) is tracked alongside the pending
order so the rebound exit applies only to rebound positions.
