# Rule tests

Each file tests one rule of the engine. The workflows run on the `rule-tests` repository. The files R01 to R15 fit the workflow schema and the action catalog on `main` at `18bc01c` (December 22, 2026). `check_workflow` accepted R01 to R16 on staging on December 22, 2026.

| Test | File | What it proves | Expected | Result |
| --- | --- | --- | --- | --- |
| R01 | `rt-01-order.yaml` | Steps run in order, and each step has a fresh context | The report says UNKNOWN for the code word | Pass on December 22, 2026. See `../runs/R01.md`. |
| R02 | `rt-02-branch.yaml` | A result selects the path | One issue for each path | Not run. Waits for activation. |
| R03 | `rt-03-join.yaml` | Two branches join again | Fails: a step reads a step that did not run | Not run. Waits for activation. |
| R04 | `rt-04-gate.yaml` | Approve, reject, revise two times, and expire | Each answer does what its name says | Not run. Waits for activation. |
| R05 | `rt-05-approvers.yaml` | Only a named person or team can approve | Dispatch refuses the other person | Not run. Waits for activation. |
| R06 | `rt-06-for-each.yaml` | Repeat over 6 items, over 1 item, and over an empty list | The report has the same order as the list | Not run. Waits for activation. |
| R07 | `rt-07-call-child.yaml`, `rt-07-call-parent.yaml` | One workflow runs another on two repositories and reads the answers | One report with two lines | Not run. The child waits for activation. |
| R08 | `rt-08-wait.yaml` | Wait for a fixed time | 10 minutes between the two issues | Not run. Waits for activation. |
| R09 | `rt-09-unrolled-loop.yaml` | Workaround: a loop written out as three passes | Passes in pass 2 or 3 | Not run. Waits for activation. |
| R10 | `rt-10-loop-in-step.yaml` | Workaround: the agent repeats inside one step | The tests pass in 10 minutes or less | Not run. Waits for activation. |
| R11 | `rt-11-failed-step.yaml` | The run continues after a failed step | Fails: the run stops | Not run. Waits for activation. |
| R12 | `rt-12-linear.yaml` | A Linear mention starts a run, and the run replies | A comment on the Linear issue | Not run. Waits for activation. |
| R13 | `rt-13-schedule.yaml` | A schedule starts a run on one repository | One issue each hour. Deactivate it after the first one. | Not run. Waits for activation. |
| R14 | `rt-14-alert.yaml` | An alert webhook starts a run | One Linear issue | Not run. Waits for activation. |
| R15 | `rt-15-ci-failure.yaml` | A failed CI check starts a run | A comment on the pull request | Not run. Waits for activation. |
| R16 | `rt-16-publish-change.yaml` | A workflow opens a pull request | A pull request. Needs the flag `workflows.custom_publish_change` | Not run. Waits for activation. |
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

1. Can one Linear workflow start from a mention and also take a gate answer from a mention? Both use the event `linear_issue_comment`.
2. Can a Linear run read a repository with the binding `{"resolve": "issue-destination"}`?

If the answer to one of these is no, the customer workflows start from a GitHub issue, and the tracker gets a gap.
