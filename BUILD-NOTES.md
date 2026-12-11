# Pump.fun 6h Paper Sprint (Sharpest) — BUILD NOTES

Competition: `u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3`
$2 pot, 8 paid places, ranked by net_pnl (SOL). Free entry
verified in the detail API (entryFeeUsd null, entryFeesUsd 0.00).
Deadline 2026-12-14T04:30Z (14 Dec 11:30 WIB). The FINAL runs on
a fresh 6h window collected after entries close — robustness
over dev-window fitting is the whole game.

## Hard gates
- Capital 10 SOL, max 5 open positions, buy ≤ 1% of real SOL
  reserve, max 16 orders/batch, latency 2 slots, no shorts.
- Fees: protocol 95 bps + creator 30 bps, tx 0.000105 SOL/order.
- Guardrails: round trip ≥ 0.01 SOL on each of ≥ 20 distinct
  coins; max drawdown ≤ 50%; net PnL > 0 SOL to qualify.
- Deterministic: two executions byte-identical (no clock,
  randomness, environment or network reads).
- Entrypoint main.ts at repo root, Node type-stripping, zero deps.

## Winner method / winner bar
Sibling 6h sprints (azazex 5e97103c: dev +0.9875 SOL, dd 0.0784,
96 coins; e919cc81: dev +0.992): reserve-gated momentum
continuation + pyramid sizing + trailing exits. Their forensics:
most coins fade, a few run 2–14x, the continuation edge lives
~30 slots after traction, holding decays, dust stakes are
fee-dominated, oversized momentum and reversion both die on
drawdown. Adopted method, written fresh as SharpRide:
reserve-gated (20–60 SOL) traction continuation, ≥ 6 distinct
buyers, price up 18–80% near the window high, 0.06 SOL probe +
0.12 pyramid adds into +5% steps to 0.5/coin, 2.5 SOL exposure
cap, 10% stop / 25% trail armed at +15% / 60-slot time exit
(probe/add and stop moved off the sibling 0.05/0.10/8% by the
coordinate sweep below; everything else kept sibling values).
One deliberate addition over the sibling: competing entry
signals in a batch are ranked by inflow strength
(net inflow × √buyers) and pyramid adds go before new probes,
so scarce position slots go to the strongest tape.
BAR: dev net PnL ≥ +0.9 SOL, drawdown ≤ 0.10, stress-20
median > −1.1 SOL.

## Design summary (mockup gate record)
Metric sprint in a known, already-approved format; design
summary recorded in entered.json, no approval wait.

## Run log
- 2026-12-12 00:00 WIB watcher run: kit RULES + requirements +
  sibling method studied; strategy.ts/main.ts/README written
  from scratch adopting the proven method.
- First grade-local (--driver process --worktree; docker not on
  this VM): net PnL +1.002563194 SOL (return +10.03%, 90%
  interval −0.618 .. +3.045), 390 fills / 96 coins / 146 round
  trips, win rate 21.2%, max drawdown 0.0760, guardrails MET,
  L1 regrade reproduced byte for byte. Fees 0.436 curve +
  0.043 tx; at 2x fees net +0.517 SOL. Top-3 coins = 83% of
  gains (without them −0.80) — tail-dependent by design, same
  profile as the sibling entries. Bar: dev +1.003 ≥ +0.9 ✓,
  dd 0.076 ≤ 0.10 ✓.
- Coordinate sweep (one knob at a time, 25 grades + 8 combo /
  neighbour grades, all on this kit's dev window): exposure cap
  2.0–3.0 and trail-arm 10–20% are inert; coin cap 0.65, trail
  20%/30%, stop 6%, hold 45/90, reserve 15–60/20–80/25–60,
  buyers 5/7, rise floor 12%/25%, lookback 20/45 and add-step
  8% all scored worse than baseline. Three knobs improved:
  probe/add 0.06/0.12 (+1.193, dd 0.067; neighbour 0.07/0.14
  +1.159 — flat), stop 10% (+1.166, dd 0.056; neighbour 12%
  +1.166, dd 0.059 — flat), add-step 3% (+1.026, dd 0.066).
  Combinations: probe+stop +1.164 (dd 0.065, top-3 75%,
  without them −0.75); adding add-step 3% hurt in every
  combination (+0.75..+1.00, dd up to 0.110), so it was
  rejected. Adopted: probe 0.06 / add 0.12 / stop 10%, rest at
  sibling values. This is a flat region, not a spike: five
  nearby parameterisations all land at +1.16..+1.19.
- Final grade-local: net PnL +1.163755702 SOL (return +11.64%,
  90% interval −0.574 .. +3.279), 383 fills / 96 coins / 144
  round trips, win rate 22.9%, max drawdown 0.0653, guardrails
  MET, L1 regrade byte-identical. Fees 0.506 curve + 0.042 tx;
  at 2x fees net +0.608 SOL. Bar: dev +1.164 ≥ +0.9 ✓,
  dd 0.065 ≤ 0.10 ✓.
- Stress-20 (20 resampled windows): median -1.18 SOL — FAILS the
  > -1.1 SOL bar by 0.08. Recorded honestly: the edge is
  tail-dependent (top-3 coins = 75% of gains); the fresh final
  window needs a runner to land. Dev bar and drawdown bar pass.
- 2026-12-12 04:03 WIB: Bro approved processing this flagged
  directory through repo/bundle/kit/submit in the main chat.
