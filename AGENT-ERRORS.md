# Errors that the agent made, and how to prevent them

State on December 22, 2026, on staging. The agent is Claude Code with the Dispatch MCP server. The source is the full session transcript: 65 calls to `check_workflow`, 54 created workflows and 19 new revisions.

## Result

The agent made 14 different mistakes in the workflow definitions. `check_workflow` found only 3 of them. Seven gave no error at all: the run completed with a wrong result, or no run started.

| Where the mistake appeared | Number | Mistakes |
| --- | --- | --- |
| `check_workflow` refused the definition | 3 | 1, 2, 3 |
| `create_workflow` refused it, after `check_workflow` accepted it | 1 | 4 |
| The run failed with `fail_unknown` | 3 | 5, 6, 7 |
| No error | 7 | 8 to 14 |

| Did the catalog have the rule? | Number | Mistakes |
| --- | --- | --- |
| Yes, and the agent missed it | 2 | 1, 5 |
| In part: the field or the rule is there, but not how to use it | 4 | 10, 11, 12, 13 |
| No | 8 | 2, 3, 4, 6, 7, 8, 9, 14 |

Of the 36 workflows for customers, 25 needed no correction of their logic. Two were refused at the first check, and nine needed a new revision later. Ten more revisions only changed the Linear team for the tests, so they are not in these numbers.

The three changes with the most value:

1. Make `check_workflow` find what `create_workflow`, the activation and the run refuse later.
2. Give a cause for each failed run and for each event that starts no run.
3. Add a short list of traps and five complete examples to `workflow_catalog`.

## The mistakes

### Found by `check_workflow`

**1. Wrong key for the day of a weekly schedule** (`p03-metrics`)

- Written: `every: weekly, on: monday`. Correct: `every: weekly, days: [monday]`.
- Message: `trigger[0].on "monday" is not a lifecycle event`.
- Cause: the agent did not use the schema, which documents `days`. The word `on` is a natural guess, and it has another meaning here.
- Prevention: the message can say "For a weekly schedule, use days: [monday]".

**2. Wrong connection name for a GitHub issue event** (`p06-architecture`)

- Written: `connections: [tracker]`. Correct: `connections: [repository]`.
- Cause: the catalog does not say which name an event needs. The label action for issues says "Bind tracker to triggered_by", so `tracker` looks correct.
- Prevention: give the connection name in each trigger entry of the catalog. The error message is a good model, because it names the correction. The second check passed.

**3. Two triggers on the same Linear event** (`rt-12b-linear-gate`)

- Written: one `linear_issue_comment` trigger that starts the run, and one that answers the approval.
- Cause: the catalog does not say that a source and event pair can appear only once. No correction exists, see [issue 5](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/5).
- Prevention: document the limit, or let two triggers share an event if their conditions are different.

### Found by `create_workflow`

**4. A parent was saved before its child was active** (`rt-07-call-parent`)

- `check_workflow` accepted the parent. `create_workflow` refused it, with a clear message.
- Cause: the description of a call step does not give this rule. Our notes had it, but the accepted check made the agent doubt the notes.
- Effect: each pair of parent and child needs two activation rounds by a person. See [issue 8](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/8).

### Found only when the run failed

**5. A child returned a boolean** (`p03-metrics-repo`)

- Written: an output that reads a field with `type: boolean`. Correct: a string with the values `"true"` and `"false"`.
- Cause: the agent missed the rule. The schema says "Each must give a string".
- The check, the activation and a manual run of the child all passed. Only the parent failed, with `fail_unknown`. See [issue 19](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/19).

**6. A new required input broke the active parent** (`p07-split` and `p07-build-card`)

- Revision 2 of the child had a new required input. The active parent was still revision 1 and did not send it.
- The parent failed with `fail_unknown`. The agent followed two wrong theories in the source code before it found the cause.
- Cause: nothing warns that an active parent calls the child without the new input. The new parent cannot be saved before the new child is active, so the pair is always broken for a time.
- Correct method with the current product: add the input as optional, activate the child, update the parent, then make the input required.

**7. A run from Linear could not read a repository** (`rt-12c-linear-repo`)

- Written: the binding `{"resolve": "issue-destination"}`.
- The agent guessed this binding from one line in the tool schema, and it did not call `check_workflow` first. That call does not check connections, so it does not find this.
- The run failed after 0 seconds with no cause. No correction is known. See [issue 11](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/11).

### No error

**8. A trigger ran on all repositories** (`p17-accessibility`, `p15-review`, `p06-change-rules`)

- The agent expected that a workflow reacts only in its own repository. It reacts in each connected repository.
- Effect: the three workflows also ran on pull requests of other tests. This cost budget and posted comments in the wrong places.
- Correction: add `equals: {left: trigger.entity.repository_name, right: <name>}` to the condition.
- Cause: the agent found no statement about this in the catalog.

**9. A merge trigger that cannot start** (`p08-issues-from-file`)

- The trigger was correct, but the flag `workflows.custom_merge_trigger` was off for the organization.
- The catalog says that a merge starts a run if the condition reads the correct field. It does not name the flag. The check and the activation passed, and nothing happened after the merge. See [issue 17](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/17).

**10. A step looked for the files of a merge** (`p08-issues-from-file`)

- Revision 1 used `change` on a merged pull request and created no issues. The exact cause is not known. Revision 2 asked for `git diff` with the parent commit, but the clone has only one commit.
- The catalog says "the clone contains one commit without history". The agent missed this in revision 2. The catalog does not say what `change` returns after a merge.
- The result was correct only because the agent in the run guessed the file from the merge message.

**11. The output schema accepted empty text** (`p05-monitor-backlog`, `p05-monitor-errors`)

- Written: `title: {type: string}` and `body: {type: string}`.
- The agent in the run returned the text `x` one time, and one item with an empty body two times. The runs were `completed`, and the tickets were created.
- Correction: `minLength` for each text, and a total that the agent must count. After this, three of three runs were correct.
- The catalog lists `minLength`, but does not say that it is necessary in practice. See [issue 13](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/13).

**12. The agent in the run wrote the fingerprint** (`p05-monitor-errors`)

- One run wrote `order_shipped` and the next wrote `order-shipped`, so one error got two tickets.
- Correction: an exact rule with one example in the instructions. This lowers the risk but does not remove it.
- The catalog asks for a stable fingerprint, but does not say how to get one from an agent. See [issue 12](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/12).

**13. A repeat run opened the same pull requests again** (`p07-split`)

- The tickets had no duplicate, but the parent built each card again. This gave four extra pull requests.
- Correction: loop over the output of the ticket step, and build only if `outcome` is `created`.
- This was a design mistake of the agent. The field `outcome` is in the catalog, but its values and this use are not explained.

**14. A workflow waited for an issue that another workflow wrote** (`p11-split` and `p11-task`)

- `p11-split` creates the issues, and `p11-task` starts when a person assigns one. No run started, because Dispatch ignores issues that a bot wrote.
- Cause: the rule is only in the source code. See [issue 22](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/22).

## Mistakes in the use of the tools

These are not in a definition, but they also cost time.

| Mistake | What happened | Prevention |
| --- | --- | --- |
| Approval answers without the app mention | Three answers were refused. The notice asked to send the same command again. | The notice gives the complete command, with the mention ([issue 4](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/4)) |
| Too many starts at the same time | 12 calls to `run_workflow` were refused | Give the limit in the tool description, and the wait time in the error ([issue 9](https://github.com/dispatch-gm-tests/workflow-test-tracker/issues/9)) |
| A run of a workflow that was not active | One call was refused, with a clear message | None. The agent must read the status first. |

## Text to add to the catalog

This list can go at the start of the `workflow_catalog` answer. It uses only facts from these tests.

```text
Before you write a definition:
- A provider trigger reacts in every connected repository. To limit it, compare
  trigger.entity.repository_name in if:.
- Name the connection repository for a GitHub repository event, issues included.
- Declare each source and event pair once.
- Weekly schedule: every: weekly, days: [monday], at: "05:00".
- A merge starts a run only if the merge trigger is on for the organization.
- An issue that a workflow created does not start another workflow.
- A clone has one commit. git log and git diff with a parent do not work.

Before you use a prompt result:
- Set minLength on each string that a later step publishes. Without it, an empty
  or placeholder text is a valid result.
- Give an exact rule and one example for each fingerprint.
- After create-or-update-issue, read outcome. Build only the items that are created.

Before you call another workflow:
- Activate the child before you save the parent.
- Return only strings from the child. For a boolean, use enum ["true", "false"].
- Add a new child input as optional first. Make it required after the new parent
  is active.
```

Five complete examples can replace most guesses:

1. Issue to plan, approval and pull request, with the trigger that answers the approval.
2. Weekly scan of one repository that writes tickets, with a fingerprint and `minLength`.
3. Parent and child over a list, with string outputs.
4. Pull request check that is limited to one repository.
5. Merged pull request to issues.

## Changes to the product

| Priority | Change | Prevents |
| --- | --- | --- |
| 1 | `check_workflow` reports an inactive child, a child output that is not a string, and a trigger whose flag is off | 4, 5, 9 |
| 1 | `check_workflow` accepts `connections` and checks them | 7, if the binding is the cause |
| 1 | `get_run` returns the failed step and a message, not only `fail_unknown` | Long searches after 5, 6 and 7 |
| 1 | A list of ignored events, with the reason: flag off, bot author, or condition not true | 9, 14 |
| 2 | A `repositories` field on a trigger. Without it, a warning: "This trigger reacts in N repositories". | 8 |
| 2 | One activation for a parent and its children, and a warning if a new child input breaks an active parent | 4, 6 |
| 2 | A fingerprint that Dispatch makes from named fields | 12 |
| 2 | A warning if a published string has no `minLength` | 11 |
| 3 | An action that returns the changed files of a pull request, also after the merge | 10 |
| 3 | A condition on each item of `for_each`, such as `outcome` equal to `created` | 13 |
| 3 | A trial run that shows what the write steps would publish, but publishes nothing | 8, 11, 12, 13 |

## What the agent must do better

- Read the schema again before it writes a key from memory. This prevents mistakes 1 and 5.
- Call `check_workflow` before each `create_workflow`. It did not do this for `rt-12c-linear-repo`.
- Run each workflow that writes tickets two times, and look for duplicates.
- Read the tickets and the comments after a run. `completed` does not mean that the result is correct.
- Read the active revision of the parent and the child before it looks for another cause.

## How to measure an improvement

Give the 36 customer specifications to a new agent that has only the MCP server, without the source code. Count the definitions that pass the first check, and the workflows that need no later correction. The values from this session are 34 of 36 and 25 of 36.

## Limits of this report

- One agent made these definitions in one day. Another agent can make other mistakes.
- The agent could read the Dispatch source code and had notes about traps. An agent without them can do worse.
- The later workflows used what the agent learned from the first ones, so 25 of 36 is not a pure first-try value.
- Gaps of the product that no definition can avoid are in `SUMMARY.md`, not here.
