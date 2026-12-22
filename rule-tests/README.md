# Rule tests

Each file tests one rule of the engine. The workflows run on the `rule-tests` repository. The files R01 to R15 fit the workflow schema and the action catalog on `main` at `18bc01c` (December 22, 2026). `check_workflow` accepted R01 to R16 on staging on December 22, 2026.

| Test | File | What it proves | Expected | Result |
| --- | --- | --- | --- | --- |
| R01 | `rt-01-order.yaml` | Steps run in order, and each step has a fresh context | The report says UNKNOWN for the code word | Pass on December 22, 2026. See `../runs/R01.md`. |
| R02 | `rt-02-branch.yaml` | A result selects the path | One issue for each path | Pass for the two paths on December 22, 2026 |
| R03 | `rt-03-join.yaml` | Two branches join again | Fails: a step reads a step that did not run | Fails as expected on December 22, 2026 |
| R04 | `rt-04-gate.yaml` | Approve, reject, revise two times, and expire | Each answer does what its name says | Pass on December 22, 2026 for approve, reject, revise and expire. An expired run has the reason `cancel_user`. |
| R05 | `rt-05-approvers.yaml` | Only a named person or team can approve | Dispatch refuses the other person | Pass on December 22, 2026: Dispatch refused the other person |
| R06 | `rt-06-for-each.yaml` | Repeat over 6 items, over 1 item, and over an empty list | The report has the same order as the list | Pass on December 22, 2026 for 6 items, 1 item and an empty list |
| R07 | `rt-07-call-child.yaml`, `rt-07-call-parent.yaml` | One workflow runs another on two repositories and reads the answers | One report with two lines | Not run. The parent waits for activation. |
| R08 | `rt-08-wait.yaml` | Wait for a fixed time | 10 minutes between the two issues | Pass on December 22, 2026: 10 minutes and 1 second |
| R09 | `rt-09-unrolled-loop.yaml` | Workaround: a loop written out as three passes | Passes in pass 2 or 3 | Pass in pass 3 on December 22, 2026 |
| R10 | `rt-10-loop-in-step.yaml` | Workaround: the agent repeats inside one step | The tests pass in 10 minutes or less | Pass on December 22, 2026: 2 test runs, less than 1 minute |
| R11 | `rt-11-failed-step.yaml` | The run continues after a failed step | Fails: the run stops | Fails as expected on December 22, 2026 |
| R12 | `rt-12-linear.yaml` | A Linear mention starts a run, and the run replies | A comment on the Linear issue | Pass on December 22, 2026 |
| R13 | `rt-13-schedule.yaml` | A schedule starts a run on one repository | One issue each hour. Deactivate it after the first one. | Pass on December 22, 2026. Deactivation requested. |
| R14 | `rt-14-alert.yaml` | An alert webhook starts a run | One Linear issue | Not run. The webhook does not exist yet. |
| R15 | `rt-15-ci-failure.yaml` | A failed CI check starts a run | A comment on the pull request | Pass on December 22, 2026. Deactivation requested. |
| R16 | `rt-16-publish-change.yaml` | A workflow opens a pull request | A pull request. Needs the flag `workflows.custom_publish_change` | Pass on December 22, 2026 |
| R17 | `rt-17-script.yaml` | A script gives a fixed result | Wait for !4789 | Waiting |

## Bindings for `create_workflow`

- R01 to R03, R06 to R11, R14 to R17: `{"repository": {"connection": "from-event"}}`
- R04, R05, R12: `{"tracker": {"connection": "from-event"}}`
- R13: `{"repository": {"source": "github", "repository_id": "<repository_ref from list_repositories>"}}`

## Sample files that the tests need

- `README.md` with a title
- `broken-app/`: a small Node app where `npm test` fails because of two bugs
- `.github/workflows/ci.yml`: a check that fails when a file with the name `FAIL` exists

## More questions for R12

1. Can one Linear workflow start from a mention and also take a gate answer from a mention? No. `check_workflow` refuses it: "workflow: trigger[1] duplicates (source "linear", event "linear_issue_comment") already declared by an earlier trigger". See `../FINDINGS.md`.
2. Can a Linear run read a repository with the binding `{"resolve": "issue-destination"}`? Not in this organization. `create_workflow` accepts it, but the run of `rt-12c-linear-repo` failed at the first step with no repository: "The run failed for an unrecognized reason." We do not know if a setting is missing.

Customer workflows that need an approval start from a GitHub issue.
