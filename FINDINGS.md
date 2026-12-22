# Findings

State on December 22, 2026, on staging. Each gap has an issue in this repository.

## Result

Of the 16 rule tests that can run today, 14 pass. R03 and R11 fail as expected, because the rule does not exist. R17 waits for !4789.

All 23 customer workflows have a result. 8 pass, 7 pass with a workaround, 4 pass in part, and 4 need a missing feature.

The most important result is R16: a custom workflow can write code and open a pull request.

## Customer workflows

| # | Workflow | Result |
| --- | --- | --- |
| 1 | Modernize an application, page by page | Pass with a workaround: one agent step builds all tickets and does the reviews |
| 2 | Recover specs from an old Java application, then evolve a feature | Pass with a workaround: all rules are in the specs, but only CI can run the Java tests |
| 3 | Ticket to pull request, in separate stages | Pass with a workaround: the stages read the earlier text from Linear |
| 4 | Application maintenance | Pass in part: the bug and the feature have a pull request, but one account gave the three approvals |
| 5 | Any team member delivers a ticket | Pass in part: two tickets at the same time, but the refusal of another person is not tested |
| 6 | One context from architecture to QA | Pass: only an API change needs the architect, and a rejection stops the run |
| 7 | From discovery to one pull request for each card | Pass: 5 cards, one pull request for each new card, and no duplicate in revision 2 |
| 8 | Agency production chain | Pass with a workaround: the instructions tell the agent to read the rules. The merge trigger works with its flag on. |
| 9 | Fit into an existing CI and deploy | Pass in part: one pull request, and the three existing CI jobs pass. No private comment and no deployment. |
| 10 | Prove a change on an environment with real data | Missing feature: the fix and a text proof work. There is no browser, no screenshot and no environment. |
| 11 | One feature as stacked changes | Missing feature: the split and the plans work. Task 2 cannot start from the branch of task 1. |
| 12 | Fix security advisories in every supported version | Missing feature: triage and versions are correct in two runs. A fix cannot go to an old version branch. |
| 13 | The advisory pipeline that the customer runs today | Missing feature: drafts work on the default branch. The merges and the old branches must stay in GitHub Actions. |
| 14 | Patch the whole fleet at once | Pass with a workaround: a site that breaks returns the status `blocked` and does not fail |
| 15 | Analyze nightly upgrade tests | Pass in part: 8 of 8 logs are correct in two runs. The test machines are outside Dispatch, and the clone has no history. |
| 16 | Daily advisories to tickets | Pass: 4 tickets, no duplicate after three runs |
| 17 | CVE scan to an approved fix | Pass: the scan made a pull request, and a second workflow reviewed it |
| 18 | Upgrades with human QA | Pass: one round of QA changes in the same pull request |
| 19 | Accessibility on every front-end change | Pass: 4 of 4 problems, no false problem |
| 20 | Check anomalies | Pass: 6 of 6 decisions are correct |
| 21 | Improve how metrics are collected | Pass with a workaround: one pull request and one ticket, and nothing for complete code. The child returns text, not a boolean. |
| 22 | Find problems before they grow | Pass with a workaround: strict fingerprint rule and minimum text lengths. Three runs made 3 tickets in total. |
| 23 | Diagnose each alert before the page | Pass: correct cause and runbook, and hidden instructions are ignored |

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
| A Linear run cannot read a repository with `issue-destination`, and the error gives no cause | bug or missing configuration | R12c | Start from a GitHub issue. | [11](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/11) |
| An agent writes the fingerprint, so a small change makes a duplicate ticket | missing feature | Workflow 22 | Give a strict rule and an example in the instructions. It worked in three of three runs. | [12](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/12) |
| A run is `completed` when the agent returns only placeholder text | bug, seen three times | Workflow 22 | Set `minLength` for each text field in the output schema. It worked in one run of the backlog monitor and three runs of the error monitor. | [13](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/13) |
| An expired gate has the end reason `cancel_user`, and the issue gets no comment | bug | R04, R05 | None found. | [14](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/14) |
| The pull request URL in a comment has a backslash, so the link is dead | bug | Workflow 3 | None tested. | [15](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/15) |
| The answers to a gate with approvers give wrong and unclear messages | bug | Workflow 6 | Connect the GitHub account first at `/account?provider=github`. | [16](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/16) |
| With the flag off, a merge trigger is accepted but starts no run. With the flag on, it works, but the step cannot see what the merge added. | missing flag notice, and no history in the clone | Workflow 8 | Ask an operator for `workflows.custom_merge_trigger`. Give the file name in the merge message. | [17](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/17) |
| The sandbox has no JDK, and the agent cannot install one | missing feature | Workflow 2 | Let CI run the tests. | [18](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/18) |
| `check_workflow` accepts a child output that is not a string | bug | Workflow 21 | Use a string with the values `true` and `false`. | [19](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/19) |
| Text filters change code blocks, so a patch in an issue does not apply | bug | Workflow 12 | None that is safe. | [20](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/20) |
| A change cannot start from another branch, and no branch is updated after a merge | missing feature | Workflows 11, 12, 13 | Merge the first task before the second. For one version, change the default branch for a short time. | [21](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/21) |
| An issue that a workflow creates cannot start another workflow, and nothing gives the cause | bug | Workflow 11 | A person writes the issue again. | [22](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/22) |
| No browser, no screenshot and no test environment | missing feature | Workflow 10 | Ask for a text proof. | [23](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/23) |
| The limit of 50 active workflows is not in the tool descriptions | unclear documentation | Activation of wave 3 | Deactivate a workflow, or ask an operator. | [24](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/24) |

## Other facts

- A revise restarts the run from the named step. The new code goes into the same pull request (workflow 18). All gates after that step open again.
- Two runs at the same time start from the same `main`. Their pull requests can conflict (workflow 4).
- The test tickets are in the Linear team DGT now. Before December 22, 2026 at 20:30 UTC they were in the team NLS. The old issue numbers in the run logs still open the correct issues.

- A gate with named approvers refuses the other persons with a clear message.
- `create-or-update-issue` updates the same issue if the fingerprint is the same.
- A repeat over an empty list does not fail the run.
- A trigger on pull requests runs on each repository of the organization. The P06, P15 and P17 reviews therefore comment on the pull requests of the other tests. Revision 2 of each has a condition on the repository name. It works: six new pull requests in other repositories got no review.
- The P03 stages have no gate. A person reviews the plan and sends `/plan` again with a remark. Each stage saves its text in Linear, because a later stage can read Linear but not the GitHub comments.
- `p05-monitor-dependencies` is not created, because it is the same as the P14 workflow.
