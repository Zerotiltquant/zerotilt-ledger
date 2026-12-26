# ZeroTilt — Public Audit Ledger

![Live Audit](https://img.shields.io/badge/LIVE_AUDIT-ONLINE-10B981?style=flat-square)
![Rule-Based](https://img.shields.io/badge/SYSTEM-100%25_RULE--BASED-8B5CF6?style=flat-square)
![Copy-Ready Pairs](https://img.shields.io/badge/PAIRS-67_COPY--READY-22D3EE?style=flat-square)
![Hard Kill-Switch](https://img.shields.io/badge/KILL--SWITCH-5_LOSSES_%2F_%E2%88%925%25_DAY-FF7A66?style=flat-square)
![Daily SHA-256 Ledger](https://img.shields.io/badge/LEDGER-DAILY_SHA--256-F5B546?style=flat-square)

**Zero Emotion. Hard Kill-Switch. Public Ledger.**

ZeroTilt is a mechanical 4-rule trend system on 67 copy-ready USDT perpetuals.
Every rule, every guard and every closed trade is published from the same public API
that powers the live page — nothing here is typed by hand.

| Official channel | Link |
|---|---|
| 🔍 **Live verification page** (no login) | https://66-42-41-18.sslip.io/proof |
| 🧾 **Public API** (JSON, no login) | https://66-42-41-18.sslip.io/api/proof |
| 💬 **Telegram** — entries, exits, daily report | https://t.me/zerotiltquant |
| 🐦 **X** — daily summary, no links in posts | https://x.com/zerotiltquant |
| 📒 **GitHub** — this public ledger | https://github.com/Zerotiltquant/zerotilt-ledger |

## Live status

**0 closed trades yet — live ledger updated daily**

| Metric | Value |
|---|---:|
| Live Day | 7 |
| Closed trades | 0 |
| Cumulative R | 0.00R |
| Return since start | +0.02% |
| Today | 0.00% |
| Live max drawdown | — |
| Win rate | — |
| Open positions | 0 |
| Kill switch | 0 / 5 |
| Daily loss guard | 0.00% used of −5% |
| As of | 2026-12-26 21:50 KST |

## The 4 rules

| # | Rule | Timeframe | Side | Live state | Distance to trigger |
|---|---|---|---:|---:|---:|
| ② | 1H StockBee Momentum Burst | 1H | LONG | ARMED | 1.90% away |
| ③ | 4H Donchian Breakout | 4H | LONG | ARMED | 2.13% away |
| ④ | 4H Breakdown Re-Entry | 4H | SHORT | ARMED | 0.19% away |
| ⑥ | 1H Distribution Breakdown | 1H | SHORT | ARMED | — |

- ② and ③ are the long engine · ④ and ⑥ are the short engine (switches on when the short bot goes live).
- Board states: ARMED = watching · IN POSITION = trade open · OFFLINE = engine not live.

## Risk Shield

| Guard | Setting |
|---|---|
| Risk per trade | 1.5% of equity · hard stop on every trade |
| Hard kill-switch | 5 consecutive losses → trading halts |
| Daily loss guard | −5% day → no new entries until the next day |
| Max leverage | 20× |
| Margin cap | 90% of equity |
| Daily entry cap | 12 entries |
| Per-symbol cap | 2 positions |
| Re-entry cooldown | 24 h after a stop-out |
| Scan interval | 30 s |

## Free open-source indicator

**ZeroTilt Risk Shield & Kill-Switch HUD [Free]** — a free Pine Script v5 risk-management overlay for TradingView: position sizing, stop distance, 1R–3R guide levels, 5-loss kill switch and daily −5% stop. No entry signals. Source and install guide: [indicators/](indicators/)

## 7-year backtest (Jan 2020 – Dec 2026)

| Run | 7-yr multiple | Avg R | Win rate | Max drawdown | Profit factor | Trades | Sum R |
|---|---:|---:|---:|---:|---:|---:|---:|
| Combined ②③④⑥ | 2,482.7× | +0.557R | 38.7% | −57.9% | 1.89 | 1,407 | +783.4R |
| Long only ②③ | 92.32× | +0.700R | 35.0% | −58.2% | 1.99 | 705 | +493.5R |
| Short only ④⑥ | 19.75× | +0.363R | 41.3% | −50.7% | 1.65 | 756 | +274.3R |

- 78 markets · 1H bars · 82.6 months · ~17.0 trades per month.
- Costs included: fees, slippage, funding.
- Long-only and short-only lines are separate account simulations; the combined line is the shared-account run.
- Historical simulation, not a forecast. Past backtests do not guarantee future returns.

## Verify a snapshot (SHA-256)

Each `daily/YYYY-MM-DD.json` carries a `sha256` field: the SHA-256 of the canonical JSON of the same document without that field — field names sorted, UTF-8, separators `,` and `:` with no spaces. Re-hash the file and compare; a single changed character breaks the match.

```python
import hashlib, json

doc = json.load(open("daily/2026-12-26.json", encoding="utf-8"))
claimed = doc.pop("sha256")

def canon(x):
    if isinstance(x, dict):
        return "{" + ",".join(json.dumps(n, ensure_ascii=False) + ":" + canon(x[n]) for n in sorted(x)) + "}"
    if isinstance(x, list):
        return "[" + ",".join(canon(v) for v in x) + "]"
    return json.dumps(x, ensure_ascii=False)

print("match" if claimed == hashlib.sha256(canon(doc).encode("utf-8")).hexdigest() else "MISMATCH")
```

The same hash appears in the snapshot table below, on the live dashboard ledger row and in the commit history of this repository.

## Daily snapshots

| Date (KST) | Live Day | Closed trades (cum) | Cum R | Return since start | Win rate | Kill switch | SHA-256 |
|---|---:|---:|---:|---:|---:|---:|---|
| [2026-12-22](daily/2026-12-22.json) | 3 | 0 | 0.00R | +0.04% | — | 0/5 | `a828befc6b0d…` |
| [2026-12-23](daily/2026-12-23.json) | 4 | 0 | 0.00R | +0.02% | — | 0/5 | `c4c5203cb5fe…` |
| [2026-12-24](daily/2026-12-24.json) | 5 | 0 | 0.00R | +0.02% | — | 0/5 | `d60a6d49d19a…` |
| [2026-12-25](daily/2026-12-25.json) | 6 | 0 | 0.00R | +0.02% | — | 0/5 | `04ef33827875…` |
| [2026-12-26](daily/2026-12-26.json) | 7 | 0 | 0.00R | +0.02% | — | 0/5 | `aa8e00aca762…` |

## What is published — and what is not

- Published: return %, R-multiples, win/loss counts, rule states, distance to trigger, guarded risk state and snapshot hashes.
- Never published: balances, position sizes, entry or exit prices, account IDs or any currency amount.

## Honest notes

- If the live row shows 0 closed trades, the system has not closed a trade yet — nothing is simulated or back-filled.
- The 7-year backtest is a historical simulation, not a forecast.
- Not financial advice. Past backtests and live results do not guarantee future returns. Restricted regions excluded (US, UK, JP, CA, AU, EEA, etc.).
