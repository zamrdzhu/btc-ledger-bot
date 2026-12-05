# STRATEGY.md — how the bot decides

## The game

The bot starts with 1 BTC of paper money and trades ETH, SOL and RAY against
BTC on 15-minute candles. Every decision is one JSON line: `hold`, or `buy` /
`sell` with a whole percent (20–100) of total holdings. Buys and sells fill at
the **next** candle's open with a 0.3% fee, so a signal must survive at least
one candle to pay. The score is `final BTC × (1 − worst drawdown)`: giving
money back hurts exactly as much as not making it, so the strategy is built
to lose little first and win second.

## Signals (per asset, independent)

Each asset keeps its own log-price EMAs — fast 12 candles (3h), slow 32
candles (8h) — plus the last closes, the open position, and a mirror of the
replay ledger (BTC balance, quantities, pending orders, latest closes), so it
always knows total holdings `E` and never issues a buy the replay would
reject for insufficient BTC.

**Enter** (only when flat): EMA(12) above EMA(32) **and** the 8-candle log
return above +1.2%. Both filters must agree — trend and momentum — so the
bot never chases a single green candle and never buys a downtrend.

**Size**: 20–30% of total holdings. The base is 30%, shrunk by the asset's
24-candle realised volatility (calmer → bigger), never below the 20%
protocol minimum. Total invested across all three assets is capped at 75%
of holdings, so one bad step can never sink the ledger.

**Exit** (full position, sell 100%): whichever comes first —
- the trend flips (EMA(12) below EMA(32) with negative 8-candle momentum),
- a 4% trailing stop from the highest close since entry,
- a 3% stop loss from the fill price.

**Drawdown brake** (on the bot's own equity estimate): past a 2% drawdown
from the equity peak it stops opening new positions; past 4% it exits
everything. This is what keeps the score's `(1 − D)` factor near 1.

## What it deliberately does not do

- No all-in bets, no averaging down, no counter-trend entries.
- No leverage, no prediction of the next candle beyond the trend filters.
- No randomness, no clock, no network: the same candle stream always
  produces the same decisions, so the two grading runs agree exactly.

## Backtest (kit practice window, Dec 1–4 2026, 288 steps)

| | score | final BTC | worst drawdown | filled trades |
|---|---|---|---|---|
| This bot | **1.045 BTC** | 1.064 BTC | 1.78% | 7 |
| Kit momentum baseline | 0.621 BTC | 0.788 BTC | 21.20% | 440 |

The practice window rose ~7–10% per asset; the bot rode the uptrends with
seven disciplined trades instead of churning on every candle. In flat or
falling regimes the same filters trade rarely and the drawdown brake keeps
losses small — the design goal is a score near 1.0 even when the market
gives nothing, and well above it when a trend runs.
