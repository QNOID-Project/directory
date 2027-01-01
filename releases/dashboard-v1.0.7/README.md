[QNOID](../../README.md) / [Releases](../README.md)

# Dashboard v1.0.7 — live cloud infrastructure

Released 1 January 2027.

The QNOID native node, Permanode, native evidence archive and Trace collection monitoring have been migrated to dedicated cloud infrastructure. The public website now displays live block statistics and timestamped, verified reconciliation and collection aggregates.

## Public access

- [Permanode dashboard](https://qnoid.org/permanode/)
- [Trace dashboard](https://qnoid.org/parano1d/trace/)
- [Live block observations](https://live.qnoid.org/live.json)
- [Permanode reconciliation statistics](https://live.qnoid.org/permanode/status.json)
- [Trace collection statistics](https://live.qnoid.org/trace/status.json)
- [Current public aggregate SHA-256 manifest](https://live.qnoid.org/status-manifest.json)
- [Current dashboard release identity](https://qnoid.org/dashboard-release.json)
- [Public fingerprint index](https://qnoid.org/fingerprint-index.json)

## Operational schedule

| Component | Schedule |
| --- | --- |
| Native node, Permanode and native evidence recording | Continuous |
| Verified public live block statistics | Five-second refresh |
| Trace collection monitoring | Every two minutes |
| Historical/live reconciliation and aggregate publication | Every four hours |

A controlled VPS reboot on 1 January verified automatic recovery of the node, recorders and scheduled collection monitoring, with no recording gaps in the tested block range. This is a bounded recovery test, not a guarantee of uninterrupted capture during every possible outage.

## Verified release snapshot

The reconciliation published at 15:09 UTC on 1 January 2027 recorded:

- 328,260 historical body-reported block heights and 11,583 additional live-recorded heights.
- 339,843 accepted body heights within the recovered range, ending at height 447,711.
- 47 historical heights without accepted body coverage; no unaccepted heights in the reconciled NFT-era window.
- 97 monitored collection profiles: 31 advanced and 66 basic.

These figures describe the release snapshot, not the continuously advancing current height. The archive is not a claim of lifetime coverage or cryptographically complete transaction inclusion. Public interactive Trace analysis remains disabled pending further software integration.

## Release verification

- [Authoritative source commit: f0785b2](https://github.com/MikeyNoid/QNOID/commit/f0785b2195b18c9f330b96008222e23b0b00264b)
- [GitHub Pages deployment workflow — success](https://github.com/MikeyNoid/QNOID/actions/runs/53159080975)
- [Pinned Permanode release snapshot](https://github.com/MikeyNoid/QNOID/blob/f0785b2195b18c9f330b96008222e23b0b00264b/dashboard/public/permanode/status.json)
- [Pinned Trace release snapshot](https://github.com/MikeyNoid/QNOID/blob/f0785b2195b18c9f330b96008222e23b0b00264b/dashboard/public/trace/status.json)

Production build identity:

```text
c8d61afbc923f21d155a7b4b2c065dda51844c59cef2b4e5899fcfe113ea0feb
```

The release verified 12 entry points and 86 indexed public files. The release changed only the ten approved dashboard files; existing research and evidence assets were preserved. Public statistics are served over HTTPS without exposing the underlying node RPC, databases or private investigation files. 
