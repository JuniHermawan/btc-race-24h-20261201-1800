# btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/JuniHermawan/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/JuniHermawan/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A dip-rider bot for the BTC 24h race on 1-minute cbBTC bars. It buys a pullback of at least 100 bps from the trailing 120-bar high once the 18-bar return turns positive, exits on a 1.0% trailing stop or a 5% take-profit, and takes one late trend entry at bar 1200 if it is still flat so a grind-up day still leaves it with a trade. Long only, $1,000 USDC start, standard library only, deterministic. Practice score on the kit dev window: net PnL +$45.13, 5 trades, max drawdown 1.29%, vs the house momentum baseline +$29.67.

## Run it

```sh
python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=yspfqw66&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
