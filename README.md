# Tokenized-Stocks 24-Hour Race Bot — Long Swing Trader

[![make.fun](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![Rank](https://make.fun/badge/stocks-race-24h-20261202-0400/xylo182/stocks-race-24h/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard)
[![Reward](https://make.fun/badge/stocks-race-24h-20261202-0400/xylo182/stocks-race-24h/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)

A long-only swing bot for the make.fun 24-hour tokenized-stocks race
(`stocks-race-24h-20261202-0400`): one program, `main.ts`, Node 22,
standard library only, speaking `agent-fun/bars-replay/v1` through the
vendored SDK shim (`vendor/makefun-bars.ts`, copied byte-for-byte from
the kit). It trades the four xStocks on Solana Raydium CLMM — NVDAX,
QQQX, SPYX, TSLAX — quoted in USDC, $1,000 paper.

## Strategy

Built for the direction the entrant expects in the race window: stocks
rise. The bot is long-biased — it buys pullbacks inside an uptrend, buys
upside breakouts when strength runs without giving a dip, and buys the
turn after a sharp slide levels off. It never shorts (the protocol is
long-only) and never sits in cash waiting for a fall.

**Entries.** One swing position per asset at a time, entered on the first
pattern that fires:

- **DIP** — the asset is rising (30-min return >= +30 bps, close above
  the 20-bar EMA) and the close is at least 25 bps under the 20-bar
  high: buy the pullback inside the uptrend.
- **PUSH** — 30-min return >= +60 bps and the close is above the 20-bar
  high: strength is running, buy the breakout rather than wait for a dip
  that may never come.
- **TURN** — a steep 4-hour slide (240-min return <= -80 bps) that has
  stopped falling (60-min return >= -10 bps) with the close above the
  30-bar low: buy the bounce.

**Sizing.** Each swing starts at 7% of equity and pyramids up to 6
tranches (42% of equity at most) on fresh entry signals while the price
keeps making higher highs. Tranches are what carry the trade count: a
single-buy swing makes 2 trades, a fully pyramided one up to 7. A buy
never takes a position past 50% of equity (the protocol cap) — each
tranche is sized against the headroom that is left.

**Exits.** Price only, checked every bar: hard stop -150 bps from the
first entry, trailing stop -55 bps from the best close since the first
entry, take-profit +600 bps from the first entry. The trailing stop is
the working exit: 55 bps is wide enough to survive a few minutes of pool
noise and tight enough to bank a run before the fade gives it back.

**Round trips.** At most 3 round trips per asset per window. On the dev
window the first swing per asset is the money-maker and re-entries after
the third round trip only bleed fees — so the bot stops after three and
keeps its gains. No cooldown after an exit: pausing cost more than it
saved, because the re-entry after a take-profit is buying into strength.
No pacer schedule: scheduled fills are pure cost.

**Determinism.** No clock, no environment, no `Math.random` — every
decision comes from the bars and the batch order. Two runs of the same
bot produce byte-identical action logs.

## Dev-window results (frozen 24 h window, grade-local --driver process)

| Metric | Value |
| --- | --- |
| Net PnL | **+$5.5982** (0.56% return) |
| Trades | 26 (0 rejected) |
| Win rate | 0.50 |
| Max drawdown | 0.61% |
| Sharpe | 0.0253 (Sortino 0.0415) |
| Fees | $2.82 |
| Per-half PnL | first +$5.10, second +$0.50 |
| Per-symbol PnL | NVDAX +$5.66 (14 trades), TSLAX -$0.06 (12 trades), QQQX/SPYX 0 trades |
| Determinism | L1 regrade reproduced, action log identical on a second run |

Dev gate (net PnL > $0) passes, and 26 trades clear the race guardrail
of at least 20 trades with 6 trades of margin.

## Baselines on the same dev window

| Baseline | Net PnL | Trades | Win rate |
| --- | --- | --- | --- |
| buy-and-hold | +$1.96 | 4 | 0.50 |
| hold-cash | $0.00 | 0 | — |
| momentum | -$36.40 | 75 | 0.128 |
| ema-cross | -$64.77 | 175 | 0.101 |
| rsi-bollinger | -$31.87 | 77 | — |
| adx-momentum | -$54.51 | 126 | — |

Active baselines all bleed from fees (10–13% win rates); buy-and-hold
passes the PnL gate but fails the 20-trade guardrail. This bot is the
only one of the set that passes both.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, stdlib only).
- `vendor/makefun-bars.ts` — the kit's SDK shim, copied byte-for-byte.
- `LICENSE` — MIT.
