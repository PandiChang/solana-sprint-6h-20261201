[![make.fun · u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![rank](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/PandiChang/solana-sprint-6h-20261201/rank.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![reward](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/PandiChang/solana-sprint-6h-20261201/reward.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)

# Reserve-Cross Rider, Staged Exits — Solana memecoin paper-trading bot

An entry for the make.fun competition **$2 Sprint: 6-Hour Solana Memecoin
Paper-Trading Bot**
([competition page](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)):
a bot that trades 10 SOL of paper money on a 6-hour replay of pump.fun
bonding-curve data. Places go by net PnL in SOL; a prize needs a net PnL
above holding cash, a round trip of at least 0.01 SOL on at least 20 coins,
and a maximum drawdown of 50% or less.

## The idea

On this dev window, chasing fresh breakouts and sniping launches both
lose money once the 2-slot execution latency is accounted for (offline
replay: a breakout strategy's median round trip is about −11%, and a
launch snipe's edge vanishes with a 5% entry-price penalty). What
survives the latency is slower, bigger money: a curve whose real SOL
reserve has crossed 35 SOL on broad buying is a coin the crowd has
already validated, and its next leg — if it comes — is large. This bot
buys only that fresh cross, in a small fixed size, and scales out in
stages instead of betting the whole position on one exit:

- **Fresh cross entry.** The first batch where a curve's real SOL
  reserve reaches 35 SOL, within 1,000 slots of that cross, the cross
  itself within 1,500 slots of launch, at least 20 distinct buyers so
  far, and cumulative sell SOL at most 25% of buy SOL. One entry per
  coin.
- **Small size, hard exposure cap.** 0.08 SOL per position (also capped
  at 1% of the curve's real reserve), at most 5 open, total exposure
  capped at 0.6 SOL.
- **Staged exits.** Sell half at +60% over cost; sell the rest at +150%
  over the remaining cost, or on a trailing stop (remaining value down
  25% from its peak after the first take-profit).
- **Tight stop and time stop.** Sell all at −5% under cost, or after
  4,000 slots held, whichever comes first.
- **Circuit breaker.** After 4 losing round trips in a row, new entries
  pause for 2,000 slots; if cumulative realised loss passes 0.40 SOL,
  entries stop for the rest of the run. Open positions are still
  managed while entries are paused.

Close values use the bonding-curve sell formula (tokens sold against
the virtual reserves, less the 1.25% curve fee and the transaction
fee), not the mark price, so partial sales are priced for their own
market impact.

## Backtest

Dev-window net PnL (see `NOTES.md` for the exact grade-local figures):
**+0.0026 SOL (+0.03%)**, 23 round trips over 17 coins, max drawdown
1.91% — just above holding cash. The margin is thin and the gains are
concentrated in the top 3 coins, so the final 6-hour window (a
different, unseen set of coins) can easily come out either side of
zero; the dev figure is a sanity check, not a forecast.

Everything is a pure function of the batches the harness sends — no
clock, no randomness, no I/O — so the two graded executions produce
byte-identical action logs.

## Layout

- `main.py` — the strategy (Python 3.13, standard library only).
- `vendor/makefun_bot.py` — the kit's agent-fun/replay/v2 Python shim,
  vendored byte for byte.
- `NOTES.md` — strategy, parameters, backtest / grade-local results,
  differences from the 9-hour entry, and the guardrail self-check.
