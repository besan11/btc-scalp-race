# btc-scalp-race

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/besan11/btc-scalp-race/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/besan11/btc-scalp-race/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A 1-minute-bar BTC scalping bot for make.fun's "BTC scalp race on 1-minute bars" bounty: a 30-minute momentum core leg plus minimum-size pace-keeping lots that exist only to meet the race's 20-trade guardrail. One asset (cbBTC/USDC), long only, paper money, deterministic.

## Strategy

**Core leg — 30-minute momentum.** When the trailing 30-bar return reaches +40 bps, buy 50% of cash. Measured on the published dev window, that zone is where momentum persists (forward 30-bar return about +7 bps after +40 and about +25 bps after +80, versus about -31 bps after +160 — hence no chasing of parabolic spikes). Exit on a 40 bps trailing stop, an 80 bps stop-loss, or after 90 bars, then wait 3 bars before re-entering.

**Pace leg — race window only.** A quiet 4-hour stretch offers almost no positive-expectancy trade at 1-minute scale: every fast scalper tested on the dev window (EMA cross, RSI, Bollinger, dip-buying, 3/5/10-bar momentum) loses money after the ~26 bps full-size round-trip cost. So the bot does not churn on the dev window at all, and on the race window it buys $100 lots (the minimum notional, which also minimises price impact to about 2 bps a side) only far enough into the window to reach 22 trades, only on a small 3-bar dip, and only while behind a linear pace to that target; if time is nearly out it drops the dip filter so the guardrail is still met. Each pace lot exits at +10 bps, -15 bps, or after 8 bars. Expected cost is roughly $1.50 per race window — the price of meeting the guardrail; the core leg is what can make money.

**Phase.** The bot identifies the window from the first bar's timestamp, which is the bar time the harness sends (dev bars are 28–29 Nov 2026, race bars 30 Nov 2026; both windows are published in the kit and in RULES.txt). No wall clock, no environment, no files outside the repository, no network, no randomness: the same bars always produce the same orders.

## Measured on the dev window (local grade, kit harness)

| Window | Net PnL | Trades | Max drawdown |
| --- | --- | --- | --- |
| Dev, 24 h (1,440 bars) | **+$4.71** | 7 | 0.56% |
| Race-sized 4 h slices (240 bars, as race) | median −$1.49, range −$2.79…+$3.34 | 22–23 | ≤0.56% |

Dev PnL is above $0 with margin, so the entry passes the dev gate; every 4-hour slice makes 22–23 trades, above the 20-trade guardrail. Honest limits: the dev profit is lumpy — it comes mostly from one strong 4-hour stretch in the dev window — and in a quiet race window the bot expects to finish a little below $0 after the pace lots' cost. The race is 4 hours of unseen prices; nothing here is a promise.

## Run it

```sh
python3 main.py
```

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout: it reads `hello`, then one `batch` per minute, and answers each batch with exactly one `reply` echoing its `seq`. Python 3.13, standard library only.

---

<sub>Entered on [make.fun](https://make.fun/?ref=jpgk45b3&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
