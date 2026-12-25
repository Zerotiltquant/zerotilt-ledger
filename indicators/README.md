# ZeroTilt Risk Shield & Kill-Switch HUD [Free]

**A free, open-source Pine Script v5 risk-management overlay for TradingView.**
Source file: [`zerotilt_risk_shield.pine`](zerotilt_risk_shield.pine) · Indicator (overlay) · `//@version=5` · 172 lines · 11,170 characters · SHA-256 `56537ca5403f9fa4f249cac85adce18b0c4ffbcbba1efcafdb16b1ab8f2d1093`

> **What this is — and what it is not.** This is an *educational risk-management helper only*.
> It draws a HUD (heads-up display) table on your chart with position size, stop distance,
> 1R/2R/3R guide levels, margin estimate, a consecutive-loss kill switch and a daily stop guard.
> It has **no entry signals, no `strategy()`, no win-rate or profit claims, and no guaranteed returns**.
> It **never connects to your exchange account** — every number you log stays on your TradingView chart.
> **Not financial advice.** Estimates exclude fees, slippage and funding.

Part of the ZeroTilt public audit ledger: [repository home](../README.md) · live verification page <https://66-42-41-18.sslip.io/proof> · public API <https://66-42-41-18.sslip.io/api/proof>

---

## Why it is on GitHub instead of the TradingView script library

TradingView's Basic (free) plan blocks public script publishing from the Pine Editor
(Publish requires a paid plan), so the verified Pine v5 source is distributed here, free of charge
(0 KRW), as an open-source file you can read line by line, copy and run yourself.
There is no paywall, no sign-up, no email, no affiliate link and no referral code in this script.

---

## Install — 3 steps, works on a free TradingView Basic account

1. Open any TradingView chart (any symbol or timeframe works — the script only uses price and ATR) and open the **Pine Editor** panel at the bottom of the screen.
2. Open [`zerotilt_risk_shield.pine`](zerotilt_risk_shield.pine) here on GitHub, click **Raw** (or the copy button), copy the whole text, then in the Pine Editor select all of the default template code and **paste** it in its place.
3. Click **Add to chart** (it reads **Update on chart** if a script is already loaded in the editor).

The HUD table appears in the **top-right corner** of the chart. With default inputs it should read
`Status: ACTIVE`, `Risk / trade: 1.5% · 15 USDT`, `Kill switch: 0 / 5` and `Daily stop: 0% / −5%`.

**Honest note about the TradingView Basic (free) plan**

- **Saving:** the Basic plan includes **1 saved script slot** in the Pine Editor. If that slot is already taken by another script of yours, you can delete or replace it, or simply skip *Save* — pasting the code and clicking **Add to chart** runs it on the chart for that session. An unsaved script lives only in the editor session and is not kept after you close it.
- **Publishing:** publishing a script to TradingView's public library requires a paid plan. That is the only reason this file is distributed here.
- The file was compiled and added to a chart on TradingView with **0 compile errors** on a Basic account (2026-12-26), before the Publish button was found to be paywalled. In that browser session the HUD table did not draw on the chart (no study output rendered — a minimal test table also produced nothing), so a pixel-level screenshot of the HUD is not included here; the script itself compiled and was added without errors.

**Try it in 30 seconds (after adding it to a chart)**

1. Set `Account size` to any example figure you like (default `1000` USDT — just an example, not a real balance).
2. Set `Consecutive losses so far` to `4` → the status row turns amber (`CAUTION · 1 LOSS TO HALT`); set it to `5` → red (`HALT · KILL-SWITCH`). Reset to `0`.
3. Set `Today's P&L (%)` to `-5` → red (`HALT · DAILY STOP`). Reset to `0`.
4. Open the alert dialog → **Create alert** → the 5 ZeroTilt alert conditions listed below are available.

---

## What the HUD shows

The HUD is a 2-column table drawn on the last bar only.

| Row | Meaning |
|---|---|
| Status | `ACTIVE` · `CAUTION · 1 LOSS TO HALT` · `CAUTION · DAILY STOP NEAR` · `CHECK · MARGIN > ACCOUNT` · `HALT · KILL-SWITCH` · `HALT · DAILY STOP` |
| Risk / trade | Risk % and the USDT amount at risk (account × risk %). Turns amber when risk per trade is above 1.5%. |
| Stop distance | Stop distance in % and the stop price built from your chosen stop mode (shows `set a stop` when no valid stop exists). |
| Position size | Position quantity in units and notional value in USDT. |
| 1R / 2R / 3R | Guide levels at 1×, 2× and 3× your stop distance from the current close. R-multiples only — no predictions. |
| Margin @ Nx | Margin required = notional ÷ max leverage, shown in USDT and as % of the account. Turns amber when margin exceeds the account. |
| Kill switch | `consecutive losses / threshold` (e.g. `0 / 5`), plus ` · HALT` when armed. |
| Daily stop | Today's P&L % against the daily stop limit (e.g. `0% / −5%`). |
| Footer | `Guides only · no entry signals · not financial advice` |

**Status priority** (first match wins): kill switch armed → daily stop hit → margin greater than the account → one loss away from the kill switch → daily stop near → `ACTIVE`.
`CAUTION · DAILY STOP NEAR` appears when today's P&L % reaches 60% of the daily stop limit (for a −5% limit: −3% or worse).
Red = halted (`HALT`), amber = caution/check, green = active.

---

## Inputs (exactly as in the script)

### 1 · Account (manual values)

| Input | Default | Range / step | What it does |
|---|---|---|---|
| Account size (USDT) | `1000` | min 10, step 100 | Example account size used for all calculations. |
| Risk per trade (%) | `1.5` | 0.05 – 10.0, step 0.05 | Fixed-fraction risk per trade. |
| Max leverage (x) | `20` | 1 – 125, step 1 | Used only for the margin estimate. |

### 2 · Stop-loss width

| Input | Default | Options / range | What it does |
|---|---|---|---|
| Stop mode | `ATR` | `ATR`, `Percent`, `Manual price` | How the stop distance is measured. |
| Long direction (stop below, targets above) | `true` | on / off | `true` = long (stop below, targets above); `false` = short (stop above, targets below). |
| ATR length | `14` | min 1 | ATR period (ATR mode). |
| ATR multiplier | `2.0` | min 0.25, step 0.25 | Stop distance = ATR × multiplier (ATR mode). |
| Stop distance (%) | `2.0` | min 0.05, step 0.1 | Stop distance = close × % (Percent mode). |
| Manual stop price (0 = off) | `0.0` | min 0 | Manual stop price; `0` disables it (Manual price mode uses \|close − stop\|). |
| Plot stop & 1R–3R guide lines | `false` | on / off | Draws the stop and 1R/2R/3R levels as horizontal lines. OFF by default. |

### 3 · Circuit breakers (manual log)

| Input | Default | Range | What it does |
|---|---|---|---|
| Consecutive losses so far | `0` | 0 – 20 | You type your current losing streak after each closed trade. A win resets it to 0. |
| Kill switch: consecutive losses | `5` | 1 – 20 | Threshold that arms the kill switch. |
| Today's P&L (%) | `0.0` | −100 – 100, step 0.05 | You type today's P&L % from your own journal. |
| Daily stop (%) | `5.0` | 0.5 – 50, step 0.5 | Daily loss limit; the HUD halts at −limit. |

### 4 · HUD

| Input | Default | Options | What it does |
|---|---|---|---|
| Show HUD table | `true` | on / off | Shows or clears the table. |
| HUD position | `Top right` | `Top right`, `Bottom right`, `Top left`, `Bottom left` | Corner where the table is drawn. |
| HUD text size | `Small` | `Tiny`, `Small`, `Normal` | Table text size. |

---

## How the numbers are calculated

| Value | Formula |
|---|---|
| Risk amount | `account size × risk % ÷ 100` |
| Stop distance | ATR: `ta.atr(ATR length) × ATR multiplier` · Percent: `close × stop distance % ÷ 100` · Manual: `\|close − manual stop price\|` (only when the manual price is > 0) |
| Stop price | Long: `close − stop distance` · Short: `close + stop distance` |
| Position size | `qty = risk amount ÷ stop distance` (units) |
| Notional | `qty × close` (USDT) |
| Margin estimate | `notional ÷ max leverage` (USDT), also shown as % of account size |
| 1R / 2R / 3R | `close ± stop distance × 1, 2, 3` (plus for long, minus for short) |
| Kill switch armed | `consecutive losses ≥ kill switch threshold` |
| Daily stop hit | `today's P&L % ≤ −daily stop %` |

If no valid stop can be computed (for example Manual price mode with the price left at `0`, or not
enough bars for ATR yet), the HUD shows `set a stop` and `—` for the dependent values.

Every number is either derived from chart price data (close, ATR) or typed in by you. The script makes
no network requests, uses no `security()`, no `strategy()`, no exchange or broker connection, and
stores nothing outside your chart.

---

## Alerts (5 `alertcondition()` events — risk guards only, never an entry signal)

| Alert condition title | Fires when |
|---|---|
| `ZeroTilt · Kill-switch HALT` | Consecutive losses reach the kill-switch threshold. |
| `ZeroTilt · 1 loss from kill-switch` | Consecutive losses are one below the threshold. |
| `ZeroTilt · Daily stop HALT` | Today's P&L % is at or below −daily stop %. |
| `ZeroTilt · Any guard HALT` | Either halt guard (kill switch or daily stop) is active. |
| `ZeroTilt · Stop guide touched` | Price closes through the computed stop guide level (crossunder for long, crossover for short). |

Set them up from TradingView's **Create alert** dialog after adding the indicator to a chart.
They are evaluated from the indicator's inputs and chart data only — the script itself sends nothing.

---

## Limits and honest notes

- Sizing and margin are **estimates** and exclude fees, slippage and funding.
- The kill-switch streak and today's P&L are **manual inputs** — the indicator cannot read your exchange account. Log them yourself after each closed trade.
- The HUD table is drawn on the last bar only; the guide lines are hidden by default.
- ATR mode needs enough history for the ATR length you choose.
- `CHECK · MARGIN > ACCOUNT` appears when the margin estimate exceeds your account size (it sits below the two HALT states in the status priority).
- Educational tool only. **Not financial advice.** Risk rules do not guarantee future results.

---

## Verify the source

```bash
sha256sum zerotilt_risk_shield.pine
# 56537ca5403f9fa4f249cac85adce18b0c4ffbcbba1efcafdb16b1ab8f2d1093
```

The file is 172 lines, 11,170 characters (UTF-8, 12,246 bytes) and starts with `//@version=5`.
The indicator title inside the script is `ZeroTilt Risk Shield & Kill-Switch HUD [Free]`
(short title `ZeroTilt Risk Shield`).

---

## Links

- ZeroTilt public audit ledger (this repository): [../README.md](../README.md)
- Live verification page (no login): <https://66-42-41-18.sslip.io/proof>
- Public API (JSON, no login): <https://66-42-41-18.sslip.io/api/proof>
- Telegram: <https://t.me/zerotiltquant>
- X: <https://x.com/zerotiltquant>

*Free to use, read and share. Educational risk-management tool only — not financial advice.*
