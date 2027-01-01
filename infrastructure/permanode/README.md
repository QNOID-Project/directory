[QNOID](../../README.md) / [Up one level](../README.md)

# Permanode

Permanode runs continuously on dedicated cloud infrastructure alongside the native Parano1d node and native evidence recorder. The dashboard refreshes verified live block and transaction-summary statistics every five seconds; each number changes independently when the recorded evidence changes. This is the observation interval, not a promise of a new block every five seconds. The transaction-summary tile identifies the archive start at block 107,822. The combined transaction-summary count adds historical summaries to complete live captures matched by observed block hash above historical height 436,128. Reorganised and duplicate captures are excluded; an incomplete live summary total is not published. Historical and live archive reconciliation runs every four hours. Check report timestamps before using coverage figures.

- [Live Permanode dashboard](https://qnoid.org/permanode/)
- [Live block and transaction-summary statistics (JSON)](https://live.qnoid.org/live.json)
- [Reconciled Permanode statistics (JSON)](https://live.qnoid.org/permanode/status.json)
- [Current public statistics fingerprint manifest](https://live.qnoid.org/status-manifest.json)
- [Current dashboard release · v1.0.9](../../releases/dashboard-v1.0.9/README.md)
- [Cloud deployment release](../../releases/dashboard-v1.0.7/README.md)
- [Parano1d research and infrastructure](https://qnoid.org/parano1d/)
- [Status at the audited commit](https://github.com/MikeyNoid/QNOID/blob/7e9680f1c1b2bc05a8527f86aff57143a1364a4e/dashboard/public/permanode/status.json)
- [Dashboard status publisher](https://github.com/MikeyNoid/QNOID/blob/7e9680f1c1b2bc05a8527f86aff57143a1364a4e/dashboard/scripts/refresh-permanode-status.py)

---

[Source snapshot · 7e9680f](https://github.com/MikeyNoid/QNOID/tree/7e9680f1c1b2bc05a8527f86aff57143a1364a4e) · 31 December 2026
