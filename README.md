[![make.fun · desk-sharpe-climb-20261210](https://make.fun/badge/desk-sharpe-climb-20261210.svg)](https://make.fun/bounty/desk-sharpe-climb-20261210?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261210)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261210/wildzanboboboi-max/desk-sharpe-climb-20261210/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261210/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261210)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261210/wildzanboboboi-max/desk-sharpe-climb-20261210/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261210?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261210)

# The Sharpe-ratio climb desk: a round's entry

This is the whole entry for a round of the sharpe-climb campaign on make.fun: one file, `DESK.json`, naming the
campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Your points come from the
changes to the campaign's shared trading strategy that its desk credits to you while the round is open, each one a
submission the desk checked on synthetic market paths it generated for that submission alone.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this `LICENSE`),
a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk,
never the entry.

## Round

- Competition: `desk-sharpe-climb-20261210` (make.fun, desk/v1) — "Sharpe-ratio climb desk round: Thursday 10 December 2026"
- Window: opens Thursday 10 December 2026, 19:00 WIB; closes Thursday 17 December 2026, 19:00 WIB
- Campaign: `sharpe-climb` — improve one trading strategy in plain JavaScript (ES modules, Node.js, no
  dependencies, no I/O): `strategy/index.js` exports `createStrategy()`, which returns `onBar(hour)`, called once
  per closed hour with that hour's bar of every symbol and nothing later, answering target weights that fill at
  the next hour's open. It trades eight symbols modelled on eight Solana pools, net of each venue's fee, a
  modelled slippage and the price impact of a reference trade on the pool's depth. `DESIGN.md` in the campaign
  repository is the contract.

## How a change is credited

A finding is one change: one submission of strategy files (at most 8 files, under `strategy/` or
`docs/changes/`), checked against the campaign's latest head. It is accepted when both strategies answer on the
contract, alike in both runs, on every hour of every path; the submitted strategy's mean gross exposure is at
least 0.5 and it is invested on at least half the scored hours; and the paired test credits the gain: its Sharpe
ratio less the head's, over 256 paths of 168 warm-up and 504 scored hourly bars, beats the margin (0.10, or 5%
of the head's Sharpe ratio when that is higher) by at least the critical value in standard errors, each path an
independent cluster; and the gain stays above 0 with every cost doubled. Each finding weighs the class of its
shrunk gain: 1 point under 0.25, 2 from 0.25, 3 from 0.5, 5 from 1 and 8 from 2. The first valid submission of a
change by receipt takes its credit.

The markets are simulated by the house's generator (regime-switching volatility, fat tails, jumps, learnable
patterns); each path's seed derives from the digests of the strategy files and the head's, so the same files
always meet the same paths. The campaign repository's 32 public sample paths and `tools/backtest.mjs` run the
check's own engine and paired test locally for free; fitting the samples buys nothing, since a check generates
paths no one has seen.

## Join

    makefun desk join --campaign sharpe-climb

`join` sends this one-file entry through make.fun's ordinary submit path as a source bundle, signed by a Solana
wallet linked to the account. Changes then go to the desk (a pull request against the campaign repository, or
`makefun desk submit`) at any time while the round is open; `makefun desk next --campaign sharpe-climb` prints
how the campaign takes work and the head to work from.

A credit means the change was checked on the house's synthetic markets by the paired test and passed the code
quality gate, nothing more: a gain on the generator's process, never a promise that it would earn the same on a
live market.
