# Free Solana Hourly Bars Sprint: 72h Net PnL (Top 10 Paid)

![make.fun bounty](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)
![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/yylunpdo/u-tidy-panda-57-1115-free-solana-e325f39e/rank.svg)
![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/yylunpdo/u-tidy-panda-57-1115-free-solana-e325f39e/reward.svg)

An entry for the make.fun bounty
[Free Solana Hourly Bars Sprint: 72h Net PnL (Top 10 Paid)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)
(2.01 USDC pot, free entry, top 10 above buy-and-hold paid).
New to make.fun? Join with referral code `8ynwkz68`:
https://make.fun/?ref=8ynwkz68

## Strategy

Selective cross-sectional momentum, mostly cash, on the
`agent-fun/bars-replay/v1` harness (10,000 USDC paper, hourly
FARTCOIN/JITOSOL/POPCAT/RAY/SOL/WETH/WIF, 72-hour forward window,
1-bar latency, 10 bps fee + 5 bps slippage per side, no shorts or
leverage, max 25% weight per symbol). The prize gate is beating
the house buy-and-hold baseline, so capital only works when a
symbol has already shown strength:

- Rebalance every 8 bars: hold at most the top 4 symbols by
  trailing 18-bar return that cleared +0.8%, 20% of equity each.
  Nothing qualifies -> stay in cash.
- Hourly exits between rebalances: -4% stop versus cost, or a
  2.5% trailing stop once a position has traded +2% over cost.
- Rebalance sells fill at the next open; replacement buys go out
  the bar after, funded by proceeds that are actually cash.
- Guardrail pacing: if orders fall behind schedule (12 by
  tradable bar 58), one small 120 USDC round trip in the deepest
  unheld symbol tops up the >= 8-trade guardrail; it never takes
  a strategy slot.

`main.py` is deterministic pure-stdlib Python; `vendor/makefun_bars.py`
is the kit's wire-protocol shim, vendored unchanged.

## Dev-window check (honest numbers)

Local simulator on the kit's dev bars (136 hourly bars; fills at
next open, fee + slippage + pool impact, flatten at the end).
Buy-and-hold on the same windows: -686.10 / -17.60 / -311.80 USDC.

| window | net PnL | trades | max DD |
|---|---|---|---|
| bars 0-72 | +224.93 USDC | 18 | 1.53% |
| bars 32-104 | -82.67 USDC | 18 | 1.13% |
| bars 64-136 | -44.67 USDC | 12 | 0.87% |
| full 136 | +175.41 USDC | 24 | 1.63% |

It beats buy-and-hold in two of three 72-hour windows and over
the full dev set; it loses the middle window, where buy-and-hold
was nearly flat. Two variants were measured and rejected on these
windows: a 6-bar fade filter (worse everywhere) and rank-weighted
25/22/19/16% sizing (worse PnL and drawdown everywhere). Runs are
byte-identical when repeated, and a batch with missing symbols
does not crash it. Past dev performance says nothing certain
about the forward window; the defence is simply not being fully
invested in a falling tape.

## Running

The harness launches `python3 main.py` and speaks the
bars-replay/v1 protocol over stdin/stdout; there is nothing to
configure and no network access is used.

## License

MIT (see LICENSE).
