# Paper bots

Three small bots that trade SPY on **Alpaca paper accounts** (simulated money, no real orders), one account per
bot. They run on GitHub Actions; this repository is public only so the Actions minutes are free. The keys are
encrypted repository secrets; without them every run stops at once and does nothing.

| Bot | Idea | Trades | Workflow |
|---|---|---|---|
| 1 Value area | Yesterday's volume profile (value area = 68 % of volume). If price leaves the value area and a 5-minute bar closes back inside, trade towards the other edge; stop at the day's extreme; out at 15:55. | about 2–3 a week | `bot1.yml` |
| 2 ICT | ICT time windows: 09:30–11:00 sweep of yesterday's PM-session (13:30–16:00) high/low, 13:30–15:00 sweep of today's lunch (12:00–13:30) range; then a structure shift with a fair-value gap and a limit entry at the gap; target the opposite level; out at 15:55. | about 2–3 a week | `bot2.yml` |
| 3 Daily mean reversion | Long VOO (SPY signals) at the close while IBS < 0.2 or Connors RSI(2) < 10 (above the 200-day average) is active; flat otherwise. ("Double 7s" was dropped on 2026-11-21 after it failed the unseen 2018–2022 check.) Market order at 15:58:40 (until 2026-12-16 market-on-close, but Alpaca paper let those expire unfilled). No stop. | about 1 entry a fortnight, holds 2–7 days | `bot3.yml` |

Bots 1 and 2 risk 10 % of equity between entry and stop (since 2026-11-21; position at most 4 × equity and 95 % of the day-trading buying power, and that cap decides the size on most days) and send entry, stop and
target to Alpaca as one bracket order, so the broker watches them. Bot 3 holds about 98 % of equity in SPY.

Rules were fixed before testing. The shared rule functions are in `bots/rules.py`; the backtest calls the same
functions. `bots/test_live.py` runs all three bots against a fake broker on past minute data.

**Since 2026-11-21 (the user's choice): only bot 3 is in use, and it runs in the same paper account as the
Williams bot** (github.com/grasmanisatvars123/williams-paper-bot). Williams trades SPY and touches only SPY, so bot 3
trades **VOO** (an S&P 500 fund that moves like SPY; the signals still come from SPY data). It trades at 15:58:40, after NOISE (15:57) and
Williams (15:58) are out. On half days (close 13:00) both bot 3 workflows decide
at 12:46 instead: extra starts at 15:30, 16:00 and 16:30 UTC catch those days and stop at once on normal days
(added 2026-11-28 after bot 3 missed the 2026-11-27 half day). Its secrets `BOT3_…` are the
Williams keys (Desktop script "Bots 3 Williams konta.bat"). Bots 1 and 2 stay without keys, so they do nothing; their
tests showed no edge.

**Since 2026-11-22 (the user's choice): "Bot 3 SSO"** (workflow `bot3_sso.yml`) runs the same bot 3 rules in its
OWN paper account (about 40,000 USD), holding **SSO** (ProShares Ultra S&P500, 2x the daily move) instead of VOO.
State and journal: `state/bot3sso/`, "Bots 3 SSO" journal pages. Secrets `BOT3SSO_ALPACA_…` (Desktop script
"Bots 3 SSO konts.bat", which checks the account before saving). Backtest note: Trading Vault
`03 Strategies/Strategy Lab/2026-11-22 Bot 3 on SSO.md` (about 2x the profit and 2x the falls of bot 3; it failed
the pre-registered drawdown check, the user chose to paper-trade it anyway).

Original setup: create three Alpaca paper accounts, then add the secrets `BOT1_ALPACA_API_KEY`, `BOT1_ALPACA_SECRET_KEY`,
`BOT2_…`, `BOT3_…` (Settings → Secrets and variables → Actions).

Nothing here is investment advice.
