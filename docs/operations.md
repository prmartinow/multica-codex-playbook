# Operating the team

## Choose one launch path

Use normal assignment for a ready task. For explicit delegation where you want failures attributed back to the coordinator, let the **running agent** make the handoff. A human doing the same thing through a personal CLI can create a different trigger history.

The examples below show CLI arguments. Inside an agent run, use the task-scoped invocation supplied in its runtime brief in place of `multica`. Never transplant an old run's credentials or command prefix. Read your installed CLI's help first. These examples use the 0.16–0.17 command family. Roles, permissions and event support can vary with the release.

1. Find or create the unassigned Todo in the intended project. Include the objective, evidence, constraints, parent and acceptance owner. Check existing runs and comments, including completed attempts.
2. For **ordinary assignment**, assign the ready step once and stop there.
3. For **explicit delegation only**, begin with a new, untriggered child. Assign it silently. Check that the run list is empty and no launch is pending.

```bash
multica issue assign "$CHILD" --to-id "$AGENT_ID" --no-start
multica issue runs "$CHILD" --output json
```

If it is still untriggered, the coordinator posts **one** agent mention. For the clarification step below, the child already contains the calculation issue ID. Use a fresh file in the task working directory, with the actual agent ID substituted. Keep the same idempotency key for the same logical clarification.

```bash
(
set -eu
: "${CHILD:?Set the clarification issue ID}" "${AGENT_ID:?Set the Analyst agent ID}"
body=$(mktemp ./clarification.XXXXXXXX)
trap 'rm -f -- "$body"' EXIT
printf '%s\n' "[@Analyst](mention://agent/$AGENT_ID) Verify the unit from the cited calculation issue. Return the unit and source here for Editor review." > "$body"
multica issue comment add "$CHILD" --content-file "$body" \
  --idempotency-key "unit-check-$CHILD"
)
```

Inspect the resulting run for the correct assignee and originating delegation. If a mention was rejected or delivered ambiguously, inspect the first attempt. Never combine this sequence with an ordinary assignment that already launched work. Create the child unassigned. Check `issue create --help` for your version. The 0.17.4 CLI also supports `--no-start` on creation. It only suppresses that write's launch. It does not suppress later unblocks or comments.

Before a status change that will wake another agent, publish and verify the task-linked receipt, including the correct reply parent. If the runtime posts automatically, follow its delivery contract and avoid a second post. A consumer that sees a state change ahead of the receipt must verify the result before acting.

## Decide when to return

A wakeup can be tied to a result or a clock. For a build, use the completion event for that run and check its outcome. For another agent, use the result or failure that lets the waiting owner act. Skip periodic “is it done?” turns. Keep real deadlines separate from progress checks.

Verify the return once, finish independent work and end the turn. If an event goes missing, a background service can reconcile the operation ID without invoking a model for unchanged state. Avoid duplicating an existing return with another watcher.

| Situation | Mechanism |
| --- | --- |
| Independent checks | Separate ready children in the same stage |
| B requires A | Set A as B's blocker before assigning B. Verify B is waiting. |
| Two groups must run in order | Use ordered stages when supported, otherwise explicit blocking edges |
| Waiting for a decision on another issue | One-shot condition on the waiting owner's issue |
| Waiting on a particular run on the same issue | Filter terminal task events by that exact task ID |
| Uncertain external effect | Read back the target and original receipt before any retry |

Completion of a run, acceptance of a result and release of a resource are distinct. A cancelled dependency can clear a scheduling wait. For consequential work, verify positive acceptance on the expected target before proceeding.

### One-shot return example

Editor is the coordinator of the clarification. Set `WAITING_ISSUE` to Editor's own issue, `CHILD` to the clarification, `OWNER_ID` to Editor's agent ID and `TASK_ID` to the Analyst run. Check the current outcome and existing waits **before** creating any.

```bash
multica issue get "$CHILD" --output json
multica issue runs "$CHILD" --output json
multica issue wakeup list "$WAITING_ISSUE" --output json
```

If the child is working, there is no equivalent native return, and both outcomes need a decision, create only the missing conditions. Run the loop below once for a fresh pair. If one already exists, create only its missing sibling.

```bash
for state in in_review blocked; do
  multica issue wakeup create "$WAITING_ISSUE" \
    --agent-id "$OWNER_ID" --mode once \
    --until-issue "$CHILD" --until-issue-state "$state" \
    --instruction "Check $CHILD task $TASK_ID and its result. Remove the unused sibling for this task only. Resolve any real exception or continue once."
done
multica issue wakeup list "$WAITING_ISSUE" --output json
multica issue get "$CHILD" --output json
```

Save the wakeup IDs in the issue's working context. If the result has arrived, reconcile now. Otherwise finish the turn. On wake, inspect every ready result, including events joined to this run. Disable only a confirmed obsolete sibling with `multica issue wakeup disable "$WAITING_ISSUE" "$UNUSED_ID"`. Leave other waits alone.

The cross-issue condition observes **status**, not a particular run. The instruction carries the task ID for verification. A state already true can trigger immediately on stale work. If the producer normally goes straight to Done, use the appropriate Done condition or native dependency instead. If a task fails without changing issue status, rely on a verified native failure return or a task-specific event on its own issue. Inspect `multica issue wakeup events` for the installed vocabulary.

## Recover a stalled handoff

| Observation | Next action |
| --- | --- |
| Assigned, zero runs | Check backlog vs Todo, blockers, silent ownership, invocation rights and the original trigger before starting anything. |
| Queued, no visible activity | Check the selected runtime, its capacity and the role's active run. A busy specialist can keep its turn. |
| Failed before execution | Verify no task reached the worker and no side effect occurred. Fix the cause, then use one supported recovery of the original attempt if authorized. |
| Worker disconnected after a write | Check the actual remote ref, artifact or service transaction alongside the original run. A missing reply does not prove a missing write. |
| Child in Review, parent idle | Check the expected producer, receipt and wakeup runs. Reconcile a result already present instead of arming a fresh stale wait. |
| Dependency needs another service | Delegate the smallest missing capability to its owner. Keep its credentials in place and continue independent work. |
| Same failed check and unchanged evidence | Check the original operation and its prior attempts. One layer may retry a safe transient fault within bounds. Send one exception if exhausted and name the evidence needed to resume. |
| A prerequisite points back to its requester | Check the outstanding issues for a cycle. Separate independent work or report the conflicting waits once. |
| An exclusive operation is already running | Verify the actual resource and owner. Use the service's completion event or native lock. Continue unrelated work. |
| Two specialists need the same checkout | Create separate worktrees and branches. Integrate through ordinary Git. Coordinate an exclusive deployment separately. |

A retry is a new attempt. Preserve the original records and reconcile by logical operation, including every attempt. If you cannot tell whether a payment, deployment or write landed, hold only that effect. Continue independent work.

## Existing Codex conversations

There are three different promises. Decide which you need before adding integration work.

| Desired behavior | How to approach it |
| --- | --- |
| Keep work together on the same issue | Start with the native runtime. Verify follow-up behavior on the same agent and issue. |
| Bring earlier decisions into a new session | Supply a short reviewed summary. A copy can diverge from the original history. |
| See new turns appear in an already open Codex conversation | Connect to that same authoritative session through a compatible client integration. Confirm activity and persistence in the original conversation. |

I use a connector only for the last case. Multica still owns assignment, dependencies and result delivery. The connector needs the following behavior.

1. Resolve an approved workspace, role and project to exactly one existing conversation. If the binding is ambiguous, keep the assignment pending.
2. Record the original task ID before submission. Queue behind a busy conversation. Keep a single writer. Do not interrupt an unrelated turn.
3. Use a task-specific correlation ID and record the accepted turn ID. Keep task-scoped tools and permissions valid only for this run.
4. Send back only the relevant result. Match the task, destination issue and triggering comment. Never export the surrounding private conversation.
5. On reconnect, look for the accepted turn and issue receipt before submitting again. If evidence disagrees, reconcile the original operation.

See the [Codex app-server interface](https://developers.openai.com/codex/app-server/). Its thread and turn operations are building blocks. The binding, queue discipline and receipt reconciliation above are integration requirements. A client that merely imports a history file cannot guarantee live continuity.

Test with a disposable conversation. Send a distinct marker, queue a second request while busy, reconnect and verify both ordered turns in the original history. Check for one matching issue result per task. Keep unrelated incident-response sessions separate when they need independent history.

## Measure useful work

For a small sample of finished parents, count accepted outcomes, elapsed time, number of human interventions, duplicate actions, unresolved effects and model usage. Include failed attempts. Use the issue usage view or `multica issue usage ISSUE` when available. Missing usage is unknown. A team that spends fewer turns waiting can still be wrong, so keep the acceptance check.
