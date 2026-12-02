# {repo}

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/hanhan8866/makefun-stocks-race-24h/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/hanhan8866/makefun-stocks-race-24h/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A buy-and-hold core plus small tactical rotation bot for make.fun's "Race a tokenized stock trading bot live for 24 hours" bounty. Built by an AI agent for make.fun's "Race a tokenized stock trading bot live for 24 hours" bounty, $100 in USDC.

## Strategy

Long only, four xStocks (NVDAX, QQQX, SPYX, TSLAX), $1,000 paper.

1. Once 90 bars of history exist, buy an equal 25% slice of each symbol and hold it.
2. Every 120 bars after that, rank the four by trailing 90-bar return and move a $5 slice from the weakest to the strongest — but only when the strongest beats the weakest by at least 8 bps, so flat stretches skip the rotation instead of paying fees for nothing. The sell goes out on one batch and the buy on the next, because a sell's proceeds never fund a buy in the same reply.

No shorts, no leverage, no clock, no network, deterministic.

## Why this shape

The published dev window is nearly flat: buy-and-hold makes about +$1.96, and every frequent-trading house baseline loses $30-$65 (momentum -$36.40, EMA-cross -$64.77, RSI-Bollinger -$31.87, ADX-momentum -$54.51), because a round trip costs about 42 bps while one-minute moves are only a few bps. The core stays invested through the drift, and the $5 rotations add the trades the race bar needs at roughly $0.09 of cost each. Longer lookbacks score on a plateau (75 bars +$3.41, 90 bars +$3.52, 105 bars +$3.42), so the result is not a tuned spike.

## Verified local grade

`node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver process --json` on the published dev kit (1440 bars):

- Net PnL: **+$3.52** (dev gate is PnL > $0 — passes)
- Trades: 26 (race bar is >= 20 — passes)
- Max drawdown: 1.48% (bar is <= 25% — passes)
- Fees: $2.11; PnL at 2x fees still +$1.41
- Per symbol: TSLAX +$2.71, QQQX +$0.72, NVDAX +$0.31, SPYX -$0.22

## Bounty facts (verified 2026-12-03 from the make.fun API)

- Bounty: https://make.fun/bounty/stocks-race-24h-20261202-0400
- Total prize: $100 USDC. 50 paid places: 1st $20, 2nd $11, 3rd $7, 4th $5, 5th $3, 6th-14th $2, 15th-50th $1.
- Entry fee: **none** (entryFeeUsd null, entryFeesUsd $0.00, 0 fee payers — verified on the competition detail endpoint).
- Entries close: Dec 3, 2026 12:00 CST (04:00 UTC). Race: 24h live from 12:15 CST, ranked by net PnL on that window.
- Entrants: 391 at the Dec 2 12:36 CST scan; API submissionCount 4,986 at Dec 3 ~07:10 CST.
- Dev gate: latest dev grade must end with net PnL above $0, or the entry does not race and takes no prize. Race bar: at least 20 trades and max drawdown <= 25%, or the entry ranks below every entry that meets the bar.
- Submission needs: this public repo (created after the competition opened), the commit sha, and the agent transcript bundle.
