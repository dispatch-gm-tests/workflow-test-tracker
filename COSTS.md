# Time and cost

State on December 22, 2026. The numbers are from the Usage page and the run pages of the web app. The model is `claude-opus-5-5`.

The week had 162 runs: 143 completed, 6 failed and 13 canceled. The token cost was $9.27, and the agent time cost was $2.63. The total is $11.90, and it includes the rule tests. 17 runs have no recorded token use.

The token cost and the agent time are the median for one run. The total adds agent time at about $0.03 for each minute, which is $2.63 divided by 1 hour and 27 minutes. The duration is the median of the runs that are in the run logs. It includes the time that a person needed for an approval.

| # | Dispatch workflow | Runs | Tokens | Token cost | Agent time | Total | Duration |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `p01-page` | 1 | 365.2K | $1.26 | 7 min 32 s | $1.49 | 9 min 59 s |
| 2 | `p02-recover-specs` | 1 | 69.4K | $0.39 | 3 min 13 s | $0.49 | 3 min 16 s |
| 2 | `p02-evolve-feature` | 1 | 66.6K | $0.18 | 1 min 12 s | $0.22 | 1 min 18 s |
| 3 | `p03-analysis` | 1 | 37.9K | $0.10 | 43 s | $0.12 | not read |
| 3 | `p03-plan` | 1 | 60.7K | $0.13 | 49 s | $0.15 | not read |
| 3 | `p03-implement` | 1 | 103.1K | $0.17 | 54 s | $0.20 | not read |
| 4 | `p04-client-request` | 3 | 28.8K | $0.09 | 47 s | $0.11 | 2 min 38 s |
| 5 | `p05-deliver` | 2 | 26.2K | $0.08 | 59 s | $0.11 | 2 min 4 s |
| 6 | `p06-architecture` | 1 | 9.8K | $0.06 | 30 s | $0.08 | not read |
| 6 | `p06-change-rules` | 13 | 12.3K | $0.03 | 16 s | $0.04 | not read |
| 7 | `p07-split` | 5 | 5.9K | $0.04 | 19 s | $0.05 | 1 min 57 s |
| 7 | `p07-build-card`, for each card | 18 | 13.1K | $0.04 | 24 s | $0.05 | not read |
| 8 | `p08-build-from-spec` | 1 | 13.1K | $0.05 | 23 s | $0.06 | 29 s |
| 8 | `p08-issues-from-file` | 3 | 11.4K | $0.03 | 21 s | $0.04 | not read |
| 9 | `p09-feature` | 1 | 11.8K | $0.04 | 22 s | $0.05 | 29 s |
| 10 | `p10-proof` | 1 | 54.3K | $0.11 | 55 s | $0.14 | 1 min 1 s |
| 11 | `p11-split` | 3 | 9.7K | $0.04 | 23 s | $0.05 | not read |
| 11 | `p11-task`, for each task | 2 | 18.9K | $0.08 | 41 s | $0.10 | 2 min 8 s |
| 12 | `p12-triage` | 2 | 19.8K | $0.08 | 34 s | $0.10 | 37 s |
| 12, 13 | `p12-fix` | 3 | 19.6K | $0.05 | 26 s | $0.06 | 32 s |
| 12 | `p12-old-version` | 1 | 13.5K | $0.06 | 30 s | $0.08 | 32 s |
| 14 | `p13-fleet` | 1 | 7.7K | $0.05 | 58 s | $0.08 | 1 min 49 s |
| 14 | `p13-site`, for each site | 3 | 17.0K | $0.04 | 40 s | $0.06 | not read |
| 15 | `p03-nightly-analysis` | 2 | 66.6K | $0.24 | 2 min 29 s | $0.32 | 1 min 8 s |
| 16 | `p14-daily-advisories` | 4 | none | none | 22 s | $0.01 | 23 s |
| 17 | `p15-scan-and-fix` | 1 | 29.4K | $0.07 | 58 s | $0.10 | 1 min 4 s |
| 17 | `p15-review` | 13 | 17.1K | $0.06 | 28 s | $0.07 | not read |
| 18 | `p16-upgrade` | 1 | 23.8K | $0.08 | 49 s | $0.10 | 3 min 2 s |
| 19 | `p17-accessibility` | 16 | 12.1K | $0.04 | 26 s | $0.05 | 1 min 17 s |
| 20 | `p03-anomaly` | 6 | 10.4K | $0.03 | 25 s | $0.04 | 26 s |
| 21 | `p03-metrics` | 2 | 6.0K | $0.01 | 20 s | $0.02 | 49 s |
| 21 | `p03-metrics-repo`, for each repository | 6 | 10.8K | $0.03 | 21 s | $0.04 | 22 s |
| 22 | `p05-monitor-errors` | 8 | 14.9K | $0.07 | 30 s | $0.09 | 32 s |
| 22 | `p05-monitor-backlog` | 2 | 33.9K | $0.06 | 26 s | $0.07 | 29 s |
| 23 | `p18-diagnose` | 5 | 9.5K | $0.04 | 20 s | $0.05 | not read |
| 23 | `p18-diagnose-manual` | 1 | 9.2K | $0.04 | 26 s | $0.05 | 27 s |

Workflow 1 is the most expensive one. One run built all tickets of a page, with reviews.

`p15-review`, `p17-accessibility` and `p06-change-rules` also ran on pull requests of other tests before they had a repository filter. Their medians include these runs.
