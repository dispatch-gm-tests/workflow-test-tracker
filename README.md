# Dispatch custom workflow tests

This repository tracks the tests of customer workflows on Dispatch staging. The names P01 to P18 are code names. The sample data is invented.

Last update: December 22, 2026. Start with `SUMMARY.md`. See `FINDINGS.md` for all the details.

## Status

| # | Workflow | Spec | Wave | Expected | Result | Last run | Gaps |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Modernize an application, page by page | [P01](prospects/P01.md) | 2 | With the publish flag | Pass with a workaround | [log](runs/01.md) | 3 |
| 2 | Recover specs from an old Java application, then evolve a feature | [P02](prospects/P02.md) | 2 | With the publish flag | Pass with a workaround | [log](runs/02.md) | 18 |
| 3 | Ticket to pull request, in separate stages | [P03](prospects/P03.md) | 2 | With the publish flag | Pass with a workaround | [log](runs/03.md) | 15 |
| 4 | Application maintenance | [P04](prospects/P04.md) | 2 | With the publish flag | Pass in part | [log](runs/04.md) |  |
| 5 | Any team member delivers a ticket | [P05](prospects/P05.md) | 2 | With the publish flag | Pass in part | [log](runs/05.md) | 10 |
| 6 | One context from architecture to QA | [P06](prospects/P06.md) | 1 | In part | Pass | [log](runs/06.md) | 16 |
| 7 | From discovery to one pull request for each card | [P07](prospects/P07.md) | 2 | With the publish flag | Pass | [log](runs/07.md) | 8 |
| 8 | Agency production chain | [P08](prospects/P08.md) | 2 | With the publish flag | Pass with a workaround | [log](runs/08.md) | 17 |
| 9 | Fit into an existing CI and deploy | [P09](prospects/P09.md) | 3 | In part | Pass in part | [log](runs/09.md) |  |
| 10 | Prove a change on an environment with real data | [P10](prospects/P10.md) | 3 | Blocked | Missing feature | [log](runs/10.md) | 23 |
| 11 | One feature as stacked changes | [P11](prospects/P11.md) | 3 | Blocked | Missing feature | [log](runs/11.md) | 21, 22 |
| 12 | Fix security advisories in every supported version | [P12](prospects/P12.md) | 3 | Blocked | Missing feature | [log](runs/12.md) | 20, 21 |
| 13 | The advisory pipeline that the customer runs today | [P12](prospects/P12.md) | 3 | Blocked | Missing feature | [log](runs/13.md) | 21 |
| 14 | Patch the whole fleet at once | [P13](prospects/P13.md) | 2 | With the publish flag | Pass with a workaround | [log](runs/14.md) | 2 |
| 15 | Analyze nightly upgrade tests | [P03](prospects/P03.md) | 3 | In part | Pass in part | [log](runs/15.md) | 17 |
| 16 | Daily advisories to tickets | [P14](prospects/P14.md) | 1 | Today | Pass | [log](runs/16.md) |  |
| 17 | CVE scan to an approved fix | [P15](prospects/P15.md) | 2 | With the publish flag | Pass | [log](runs/17.md) |  |
| 18 | Upgrades with human QA | [P16](prospects/P16.md) | 2 | With the publish flag | Pass | [log](runs/18.md) |  |
| 19 | Accessibility on every front-end change | [P17](prospects/P17.md) | 1 | Today | Pass | [log](runs/19.md) |  |
| 20 | Check anomalies | [P03](prospects/P03.md) | 1 | In part | Pass | [log](runs/20.md) |  |
| 21 | Improve how metrics are collected | [P03](prospects/P03.md) | 2 | With the publish flag | Pass with a workaround | [log](runs/21.md) | 19 |
| 22 | Find problems before they grow | [P05](prospects/P05.md) | 1 | Today | Pass with a workaround | [log](runs/22.md) | 12, 13 |
| 23 | Diagnose each alert before the page | [P18](prospects/P18.md) | 1 | Today | Pass | [log](runs/23.md) |  |

The expected results come from the Dispatch code on `main` at `18bc01c`. They are not test results.

## Words for the result

| Result | Meaning |
| --- | --- |
| Pass | All steps ran as the customer described them |
| Pass with a workaround | It ran, but we changed a step |
| Pass in part | It ran, but the test did not prove one condition, or a customer step is outside Dispatch |
| Missing feature | A component does not exist |
| Missing rule | The engine cannot express the flow |
| Bug | It exists, but it does not work as documented |

## Content

- `SUMMARY.md`: the result, the ranked gaps and what a customer can use now
- `AGENT-ERRORS.md`: the mistakes that the agent made in the definitions, and how to prevent them
- `COSTS.md`: the cost and the time of each workflow
- `prospects/`: the steps, the build notes and the tests for each prospect
- `rule-tests/`: one small workflow for each rule of the engine
- `CAPABILITIES.md`: what Dispatch can do today, and what is in progress
- `workflows/`: the exact definitions that ran, one folder for each code name
- `runs/`: the run logs
- `templates/`: the formats for a gap and for a run log

Each gap is a GitHub issue in this repository. Use the labels `missing-feature`, `missing-rule`, `bug` and `docs`.
