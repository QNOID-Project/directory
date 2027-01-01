[QNOID](../../README.md) / [Releases](../README.md)

# Dashboard v1.0.8 — live transaction summaries

Released 1 January 2027.

## Dashboard changes

- The Permanode archive overview shows latest recorded block, transaction summaries, partial responses and historical blocks captured, in that order, without tile subtitles.
- The blockchain timeline headline displays the latest recorded block.
- The block and transaction-summary counters refresh every five seconds and animate when their respective values change.
- Trace coverage displays the verified percentage and recovered block range; the underlying gap evidence is preserved.
- Desktop and mobile retain the existing design and layouts. Public interactive Trace analysis remains disabled pending integration.

## Evidence accounting

The live transaction-summary total counts complete native captures matching the observed chain and Permanode block bodies, once per accepted height above 436,128. Historical and live ranges do not overlap. Duplicate captures, superseded hashes and conflicting counts are excluded. The live transaction total is withheld when full matching evidence for the live ranges is unavailable. This counts recorded summaries, not mempool transactions or a claim of cryptographically complete lifetime transaction inclusion.

At the release regression test, the real HTTPS feed recorded height 447,870, 14,300 additional live transaction summaries and 578,327 historical transaction summaries: 592,627 combined. The live count continues to change. The production generator dry run completed in 131.01 ms; no node or recorder service was restarted during the upgrade.

## Verification

- [Source commit: cc90745](https://github.com/MikeyNoid/QNOID/commit/cc90745ba866983475ccebe62c3949f894ef0bc4)
- [GitHub Pages build and deployment — success](https://github.com/MikeyNoid/QNOID/actions/runs/53166581472)
- [Automated desktop/mobile regression test](https://github.com/MikeyNoid/QNOID/blob/cc90745ba866983475ccebe62c3949f894ef0bc4/dashboard/scripts/test-live-dashboard.mjs)
- [Permanode](https://qnoid.org/permanode/)
- [Trace](https://qnoid.org/parano1d/trace/)
- [Live aggregate feed](https://live.qnoid.org/live.json)
- [Current release identity](https://qnoid.org/dashboard-release.json)
- [Public fingerprint index](https://qnoid.org/fingerprint-index.json)

Production build identity (local test and GitHub Pages matched):

```text
ef90a2641b73d350b93e0d3c0e668da8f822d80c41e6bfbaecb2ec50f8fdd2fe
```

Live statistics generator SHA-256:

```text
2fe61115ceeededfefa299abc3a8911a5429d235c70bcc2e73e484cc3e96ba8b
```

Verified 12 entry points and 86 indexed public files. The desktop (1440 px) and mobile (390 px) tests passed with real starting statistics plus isolated, deterministic animation changes. Lint reported eight warnings and zero errors. Only six dashboard files changed; all existing research and evidence assets were preserved.

See [v1.0.7 cloud deployment](../dashboard-v1.0.7/README.md) for the original cloud migration and bounded reboot-recovery test. The collection and four-hour reconciliation schedules remain unchanged.
