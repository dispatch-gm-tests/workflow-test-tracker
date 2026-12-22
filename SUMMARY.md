# Summary

State on December 22, 2026, on staging, with the flags for this organization on.

Dispatch can do 15 of the 23 customer workflows from start to end. Four more work in part. Four need a feature that does not exist.

| Result | Number | Workflows |
| --- | --- | --- |
| Pass | 8 | 6, 7, 16, 17, 18, 19, 20, 23 |
| Pass with a workaround | 7 | 1, 2, 3, 8, 14, 21, 22 |
| Pass in part | 4 | 4, 5, 9, 15 |
| Missing feature | 4 | 10, 11, 12, 13 |

## Gaps, by the number of workflows

A blocked workflow cannot reach its goal. An affected workflow needs a workaround or a person.

| Rank | Gap | Blocks | Affects | Issue |
| --- | --- | --- | --- | --- |
| 1 | A change cannot start from another branch, and no branch is updated after a merge | 11, 12, 13 | | [21](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/21) |
| 2 | No browser, no screenshot and no test environment | 10 | 12 | [23](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/23) |
| 3 | A workflow cannot push a correction to its open pull request | | 3, 4, 5, 18 | [10](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/10) |
| 4 | No join after a branch that did not run | | 1, 4, 5 | [1](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/1) |
| 5 | The clone has no history | | 8, 15 | [17](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/17) |
| 6 | An agent writes the fingerprint, so a duplicate ticket is possible | | 7, 22 | [12](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/12) |
| 7 | Text filters change code blocks | | 10, 12 | [20](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/20) |
| 8 | An issue that a workflow creates cannot start another workflow | | 11 | [22](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/22) |
| 9 | No loop until a condition is true | | 1 | [3](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/3) |
| 10 | No continue after a failed step | | 14 | [2](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/2) |
| 11 | The sandbox has no JDK | | 2 | [18](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/18) |

Two more gaps have an effect on each workflow with an approval on GitHub: an answer without the app mention ([4](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/4)), and a rejection that posts nothing ([7](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/7)). A failed run with no cause ([6](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/6)) makes each problem slower to find. The other issues are bugs or documentation faults with a workaround.

## What a customer can use now

| Workflow | Limit |
| --- | --- |
| 6 One context from architecture to QA | The approver must first connect the GitHub account to Dispatch |
| 7 Discovery page to one pull request for each card | Activate the child workflow before the parent |
| 16 Daily advisories to tickets | The advisories are files in the repository |
| 17 CVE scan to an approved fix | None found |
| 18 Upgrades with human QA | Each approval after the restarted step opens again |
| 19 Accessibility on front-end changes | Add a condition on the repository name |
| 20 Check anomalies | None found |
| 23 Diagnose an alert | A webhook and its secret are necessary |

The workflows that write code need the publish flag. The start after a merge needs the flag `workflows.custom_merge_trigger`.

## Time and cost

- The last eleven runs without an approval took from 28 to 73 seconds.
- The cost is known for three workflows only: $0.01 for a run of 16, $0.03 to $0.15 for 19, and $0.07 to $0.10 for 22. These costs include tokens and agent time.
- The other costs are only on the run pages. The MCP does not return them.

## Not tested

- The refusal of a second person in workflows 4 and 5, because one account gave all approvals.
- The private comment in workflow 9, because it needs Jira Service Management.
- The comparison with the built-in Issue to Code in workflow 10.
- One approval for the first fix in workflow 12, and the start on the private repository after a merge in workflow 13.
- The rule test R17, because it waits for !4789.
- The gaps are not compared with the DISP issues.
