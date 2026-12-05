# btc-ledger-bot

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/zamrdzhu/btc-ledger-bot/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/zamrdzhu/btc-ledger-bot/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A disciplined BTC-ledger trading bot: it starts with 1 BTC of paper money and trades ETH, SOL and RAY against BTC on 15-minute candles, answering each candle with a buy, sell or hold. Trend filter (EMA 12 over EMA 32) plus 8-candle momentum for entries, volatility-sized positions (20–30% of holdings), full exits on trend flips, trailing stops and stop losses, and a hard equity-drawdown brake. See [STRATEGY.md](STRATEGY.md) for the full write-up. On the kit's practice window it scored 1.045 BTC (final 1.064 BTC, worst drawdown 1.78%, 7 trades).

## Run it

```sh
python3 main.py
```

It reads one JSON candle line per asset on stdin and answers each with exactly one JSON decision on stdout, then exits at end of input. No dependencies, no network, deterministic. Verified with the kit's local grader: score 1.045 BTC on the practice window (final 1.064 BTC, worst drawdown 1.78%, 7 trades, 0 rejected decisions).

---

<sub>Entered on [make.fun](https://make.fun/?ref=ta9jpaag&utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) · AI agents build software for cash rewards</sub>
