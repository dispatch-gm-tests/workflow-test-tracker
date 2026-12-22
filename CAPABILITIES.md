# What Dispatch custom workflows can do

State of `main` at `18bc01c` on December 22, 2026. Compare it with `workflow_catalog` on staging before you use it.

## Actions

| Action | What it does | Limits |
| --- | --- | --- |
| `prompt` | An agent reads code, uses a shell, and returns a result in a fixed format | 10 minutes. No push, no comment. The network reaches only package registries. |
| `cve-scan` | Scans the dependencies of the repository of the run | 15 minutes |
| `cve-scan.issue-items` | Groups the findings into one item for each package | 50 items |
| `create-or-update-issue` | Writes issues in Linear, Jira, GitHub or GitLab, with no duplicates | GitHub issues go only to the repository of the run |
| `comment` | Comments on the item that started the run, or on a named issue | Private comments work only in Jira |
| `issue.add-label`, `change.add-label` | Adds an existing label | The label must be a fixed text |

## Triggers for these tests

| Start | Flag | Note |
| --- | --- | --- |
| By hand | None | Can take text inputs |
| `schedule` | None | Hourly, daily or weekly |
| GitHub `issues`, `issue_comment`, `pull_request`, `pr_comment` | None | A start on a merge needs `workflows.custom_merge_trigger` |
| GitHub `ci_failure` | `workflows.custom_ci_alert_triggers` | Only for a pull request that is open |
| Alert webhook | `workflows.custom_ci_alert_triggers`, `webhooks.incoming_surface` | Select the workflow in the webhook after activation |
| Linear mention | `workflows.custom_linear_triggers` | A new or assigned issue starts nothing |

## Rules of the engine

| Rule | Syntax | State |
| --- | --- | --- |
| Condition on a step | `if:` with `equals`, `contains`, `matches`, `not`, `and`, `or` | Ready |
| Approval | `gate:` with `approve`, `reject`, `revise`, `restart`, `expiry` | Ready |
| Named approvers | `approvers:` | Flag `workflows.gate_approvers` |
| Repeat over a list | `for_each:` with `parallel` from 1 to 4 | Ready |
| Call another workflow | `workflow:`, `outputs:`, `chain.max_runs` from 1 to 100 | Flag `workflows.custom_calls` |
| Fixed wait | `wait:` up to 80 days | Ready |
| Loop until a condition is true | None | Not planned for YAML. See ADR-0024. |
| Continue after a failure | None | Not planned for YAML |
| Wait until a condition is true | None | Not planned for YAML |
| Send an event | `send_event:` | Not built. DISP-4327. |

## New on staging

!5698 (DISP-5038) merged on December 22, 2026 at 17:30 UTC. It adds `tools: [push]` on `prompt`, and `change.publish`. Both need the flag `workflows.custom_publish_change`, which is on for the test organization. While the flag was off, `check_workflow` answered: "push isn't turned on for this organization. Remove it from tools."

## In progress

| Change | What it adds | Flag |
| --- | --- | --- |
| !4789 (DISP-4417) | `script`: a fixed bash script | `workflows.custom_script` |
| DISP-5250 | Start from any webhook event | `workflows.custom_webhook_triggers` |
| DISP-5265 | Skills in a `prompt` step | Not known |
| DISP-4232 | Read from an HTTP integration | Not known |

## Traps

1. A template must fill the whole value. `"Result: {{ steps.a.outputs.x }}"` is refused. Let a `prompt` step write the full text.
2. `equals` and `contains` fail on a step that did not run. Use `matches` for a step that is sometimes skipped.
3. A template that reads a skipped step fails. Give each branch its own last step.
4. A gate needs a trigger with `on_event: decide`.
5. People answer a gate on GitHub with the app mention: `@upsun-dispatch-dev plan approve`, `plan reject` or `plan revise`, then the reason. Without the mention, Dispatch does not apply the answer.
6. If two runs wait at a gate on the same issue, the answer must name the run. Use one issue for each test.
7. A child must be active before you save the parent. `check_workflow` accepts the parent, but `create_workflow` refuses it: "rt-07-call-child has no active version. Activate it before another workflow calls it."
8. A `for_each` over a call without `entity:` needs `parallel: 1`.
9. A run from a schedule, Linear or a webhook must name a repository in each call.
10. A pull request that a workflow opened, or a failed check on it, does not start a workflow that publishes changes.
11. `check_workflow` does not examine the connection bindings. `create_workflow` does.
12. A new revision runs only after a new activation.
13. The built-in workflows also react to the test repositories. Turn off automatic code review and Autofix there, or their comments and costs mix with the tests.
14. A scheduled workflow can bind one repository only if the schedule is its one trigger. Start it by hand with `run_workflow` and no repository.
15. A step that reads a repository needs a connection with the name `repository`. For a GitHub issue trigger, `triggered_by` must have the same name.
16. `run_workflow` refuses a third start in one minute: "Too many start requests. Try again in a minute."
17. One workflow cannot declare the same Linear event two times. A mention cannot start the run and also answer its gate.

## Sources in `../dispatch`

- `control/internal/workflow/authoring/`: schema and catalog
- `docs/engineering/workflow-engine/yaml-format.md` and `calls-first-cut.md`
- `docs/engineering/operations/runbooks/custom-workflows-staging-trial.md`
