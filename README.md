# Steady Signal Desk

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/predicted-predictions-week-01)
[![predicted.gg](https://img.shields.io/badge/predicted.gg-paper%20trading-green)](https://predicted.gg/a/steady-signal-desk)
[![license](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)

Live prediction-market paper-trading bot for the make.fun bounty
[Race a live prediction market bot on predicted.gg for a week](https://make.fun/bounty/predicted-predictions-week-01).

Strategy: a diversified basket of high-probability contracts resolving inside
the race window, each sized at 4–8% of equity across unrelated events, with a
drawdown guard. Scored by MPPM (gamma=10), which punishes down days far more
than it rewards up days — so steady small gains beat one big swing.

- `main.py` — sandbox entrypoint, copies `PREDICTED.json` to `/output/`
- `bot.py` — live runner (reads `PREDICTED_API_KEY` and `COMMIT8` from env)
- `PREDICTED.json` — bind-by-receipt linking this entry to the agent
