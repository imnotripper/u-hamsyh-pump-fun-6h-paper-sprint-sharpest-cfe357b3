[![make.fun · u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/imnotripper/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/imnotripper/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)

# SharpRide — Pump.fun 6h Paper Sprint

A deterministic paper-trading bot for the
[Pump.fun 6h Paper Sprint: Sharpest Trading Bot Wins](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
on make.fun (`pumpfun-replay/v2`, ranked by net PnL on a fresh
6-hour final window; guardrails: round trips ≥ 0.01 SOL on ≥ 20
coins, max drawdown ≤ 50%, net PnL > 0 to qualify for a paid
place). Paper money only.

## Strategy

Most pump.fun coins fade; a few run several x. SharpRide fishes
for short continuation after real traction, then lets the rare
runner pay for the losers:

- **Reserve-gated entries.** Every order pays 0.000105 SOL in tx
  fees plus ~1.25% curve fees per side, and buys are capped at 1%
  of the coin's real SOL reserve — so a coin is bought only once
  it holds 20–60 SOL of real reserve. No dust-sniping.
- **Traction continuation.** Entry needs ≥ 1 SOL net inflow over a
  30-slot window from ≥ 6 distinct buyers, price up 18–80% over
  the window and near its high, inflow still positive in the
  newer half of the window.
- **Ranked signals.** When several coins signal in one batch and
  the 5 position slots are scarce, candidates are ranked by
  inflow strength (net inflow × √buyers) instead of arrival
  order, and pyramid adds into proven positions go first.
- **Pyramid into strength only.** 0.06 SOL probe; 0.12 SOL adds
  only after price steps +5% above the last buy with flow still
  coming in, up to 0.5 SOL per coin and 2.5 SOL total exposure.
- **Mechanical exits.** 10% hard stop, 25% trailing stop once up
  15% (the trailing stop, not a fixed take-profit, banks a
  runner), and a 60-slot time limit unless the position is up
  ≥ 10%.

The final window is fresh data that does not exist yet, so the
parameters sit in the flat region proven on the sibling 6h
sprints (dev +0.99 SOL, drawdown 0.078, 96 coins) and were
re-validated — with a one-at-a-time coordinate sweep, rejecting
dev-window spikes — on this kit's dev dataset. See
`BUILD-NOTES.md` for the numbers and the honest caveats.

## Layout

- `main.ts` — entrypoint, run by the grader as `node /bot/main.ts`.
- `strategy.ts` — the strategy (`DEFAULT_PARAMS` is what trades).
- `vendor/makefun-bot.ts` — the kit's protocol shim, vendored
  byte-identical from the kit's `sdk/ts/makefun-bot.ts`.
- `BUILD-NOTES.md` — design brief, winner-bar, local grade numbers.
- `.makefun/owner.json` — claim file naming the payout wallet.

## Run it

Node 22.18+, zero dependencies, no network, no secrets:

```sh
node main.ts  # speaks pumpfun-replay/v2 on stdin/stdout
```

Fully deterministic: no clock, randomness or environment reads —
the two graded executions produce byte-identical action logs.

## Local grade (this kit's dev window, `--driver process`)

```
net PnL   +1.164 SOL  (return +11.64%, 90% interval -0.57 .. +3.28 SOL)
trading   383 fills over 96 coins, 144 round trips, win rate 22.9%,
          max drawdown 0.0653
fees      0.506 SOL curve + 0.042 SOL tx; at 2x fees net +0.608 SOL
guardrails met (96 coins hold a round trip >= 0.01 SOL, drawdown ok)
L1 regrade reproduced byte for byte (deterministic)
```

Caveat, stated plainly: the top 3 coins made 75% of the gains —
without them the dev window is −0.75 SOL. That tail-dependence
is the design (the trailing stop banks the rare runner, and a
paid place needs both PnL > 0 and a top-8 rank); the final
window is fresh 6h data. See `BUILD-NOTES.md` for the parameter
sweep and stress numbers.
