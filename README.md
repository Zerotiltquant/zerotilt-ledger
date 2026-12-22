# ZeroTilt · P3 — Public Audit Ledger

Daily snapshots of the live ZeroTilt account (mechanical 4-rule trend system,
USDT perpetuals). Each file is refreshed through the day and frozen when the next day starts. Every number here is produced by the same public API that powers the
live page — nothing is edited by hand.

- **Live page:** https://66-42-41-18.sslip.io/proof
- **Public API:** https://66-42-41-18.sslip.io/api/proof
- **What is NOT published:** balances, position sizes, entry/exit prices, account IDs.
  Only return %, R-multiples, rule states and guarded risk state are recorded.

## Daily snapshots

| Date (KST) | Live Day | Closed trades (cum) | Cum R | Return since start | Win rate | Kill switch | SHA-256 |
|---|---:|---:|---:|---:|---:|---:|---|
| [2026-12-22](daily/2026-12-22.json) | 3 | 0 | 0.00R | +0.04% | — | 0/5 | `12f974871697…` |

Each `daily/YYYY-MM-DD.json` file carries its own `sha256` over the canonical JSON
(without the `sha256` field). Re-hash to verify a snapshot was not altered.

## Honest notes

- If the Live Ledger shows 0 closed trades, the system has not closed a trade yet —
  nothing is simulated or back-filled.
- The 7-year backtest (+0.557R avg · 38.7% win · MDD −57.9% · PF 1.89) is a historical
  simulation, not a forecast.
- Not financial advice. Past backtests and live results do not guarantee future returns. Restricted regions excluded (US, UK, JP, CA, AU, EEA, etc.).
