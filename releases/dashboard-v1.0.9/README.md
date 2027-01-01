[QNOID](../../README.md) / [Releases](../README.md)

# Dashboard v1.0.9 — transaction summary archive scope

Released 1 January 2027.

The Permanode transaction summaries tile now includes the caption **Since block 107,822**, derived from the validated historical archive start height. Other tiles remain without subtitles. Both desktop and mobile retain the same layouts, colours and recorded-value-triggered animations.

The total still combines historical transaction summaries and verified additional live summaries. It refreshes every five seconds, independently of the block counter. This is an archive observation total, not a lifetime transaction count or a claim of complete coverage; earlier unavailable history and partial responses remain documented. No changes were made to acquisition, reconciliation, collection monitoring or the live statistics generator.

## Verification

- [Source commit: 9280e3b](https://github.com/MikeyNoid/QNOID/commit/9280e3be44ec93e015c744f8a271577d9e98dbcc)
- [GitHub Pages build and deployment — success](https://github.com/MikeyNoid/QNOID/actions/runs/53170111373)
- [Desktop/mobile regression test](https://github.com/MikeyNoid/QNOID/blob/9280e3be44ec93e015c744f8a271577d9e98dbcc/dashboard/scripts/test-live-dashboard.mjs)
- [Permanode](https://qnoid.org/permanode/)
- [Trace](https://qnoid.org/parano1d/trace/)
- [Current release identity](https://qnoid.org/dashboard-release.json)

Production build identity (local verification and GitHub Pages matched):

```text
6bb888c14379ef846732cd96c35acef50da18749f0345f012ec0b3a9b3134ff9
```

The local release test verified all 171 tracked dashboard files, 12 entry points and 86 indexed public files. At the tested live observation, block height was 447,932 and combined transaction summaries were 592,696 (578,327 historical and 14,369 additional live). These are time-specific observations. Desktop (1440 px) and mobile (390 px) layout, caption and independent animation tests passed with real initial statistics and isolated deterministic changes. Lint: eight warnings, zero errors. Locked dependency installation reported zero vulnerabilities.

Only four dashboard files changed. Existing research, evidence, public endpoints and cloud schedules were preserved.

See [v1.0.8](../dashboard-v1.0.8/README.md) for the evidence accounting method and [v1.0.7](../dashboard-v1.0.7/README.md) for the cloud deployment.
