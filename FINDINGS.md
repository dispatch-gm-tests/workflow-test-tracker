# Findings

State on December 22, 2026, on staging. Each gap has an issue in this repository.

## Result so far

Of the 16 rule tests that can run today, 12 pass. R03 and R11 fail as expected, because the rule does not exist. R07 waits for an activation. R14 waits for a webhook. The expiry part of R04 is still open. R17 waits for !4789.

The most important result is R16: a custom workflow can write code and open a pull request.

## Gaps

| Gap | Type | Found in | Workaround | Issue |
| --- | --- | --- | --- | --- |
| No join after a branch that did not run | missing rule | R03 | Give each branch its own last steps. The definition repeats the same steps. | [1](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/1) |
| No continue after a failed step | missing rule | R11 | Let a `prompt` step catch the problem and return a status. This does not work for the other actions. | [2](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/2) |
| No loop until a condition is true | missing rule | R09, R10 | Two workarounds pass. R09 writes the loop as three passes. R10 repeats inside one agent step, with a limit of 10 minutes. | [3](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/3) |
| Gate answer without the app mention: the notice tells the user to repeat an answer that cannot work | bug | R04 | Always write the app mention first. | [4](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/4) |
| A Linear mention cannot start a run and also answer its gate | missing feature | R12 | Start from a GitHub issue. There, `issues` starts the run and `issue_comment` answers the gate. | [5](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/5) |
| A failed run gives `fail_unknown` with no cause | bug | R03 | Open the run page in the web app. | [6](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/6) |
| A rejected gate posts nothing on the issue | missing feature | R04 | None found. | [7](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/7) |
| `check_workflow` accepts a parent whose child is not active | bug | R07 | Activate the child first. This adds one more wait for an owner or an admin. | [8](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/8) |
| The limit on manual starts is not in the tool description | unclear documentation | All rule tests | Start two runs, then wait 75 seconds. | [9](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/9) |
| A workflow cannot push a correction to its open pull request | missing feature | Catalog, not tested in a run | A person corrects it, or starts again | [10](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/10) |

## Other facts

- A gate with named approvers refuses the other persons with a clear message.
- `create-or-update-issue` updates the same issue if the fingerprint is the same.
- A repeat over an empty list does not fail the run.
- The wave 1 workflows and the first wave 2 workflows (P07 child, P15, P03 stages) are created, but they did not run yet. They wait for activation.
- `p07-split` is written and valid, but not created. Its child must be active first.
- The P03 stages have no gate. A person reviews the plan and sends `/plan` again with a remark. Each stage saves its text in Linear, because a later stage can read Linear but not the GitHub comments.
- `p05-monitor-dependencies` is not created, because it is the same as the P14 workflow.
