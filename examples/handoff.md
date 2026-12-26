# Try it · Can the Editor unblock itself?

This exercise tests parallel work, delegation by a specialist and a return to the original owner. All numbers are fictional. Use the three roles in the [setup guide](../docs/setup.md).

## Give the Coordinator one assignment

Create a new, unassigned Todo in Release Lab titled **Check the release note**. Paste the following block, then assign the issue once to Coordinator. Do not separately create the children if the Coordinator is doing it.

```text
Deliver one accurate sentence for human review. Stay inside this project.
Use only these facts and Multica. Allow task-local scratch files for
Multica requests and results. No project edits or external requests.

The draft says “The export is 40% faster.”
The benchmark shows a duration of 50 before and 30 after.
The benchmark legend says the unit is seconds.

Start two independent child issues.
1. Analyst receives both durations and the legend. Ask for the change
   in duration, with the denominator and units. Include the legend in
   this child's description so that it remains available as evidence.
2. Editor receives the draft and the two values without units.
   For this exercise, require the Editor to verify the unit directly
   with the Analyst on a separate clarification issue, even if the
   Editor can see the legend elsewhere. Supply the Analyst's agent ID
   and the calculation issue ID. Never ask a person for the unit.

The Editor owns that clarification and its return. The Analyst can
read the calculation issue for the legend. Avoid a dependency cycle.
The Editor should finish its turn while waiting and resume on evidence.
Accept each child only after checking its result. Return the final
sentence and links to the evidence on this parent. Leave it in Review.
```

## What you should see

| Issue | Owner | Expected result |
| --- | --- | --- |
| Check the release note | Coordinator | Two children and one final sentence |
| Calculate the change | Analyst | (50 − 30) / 50 = 40% less time |
| Check the wording | Editor | One clarification, then corrected copy |
| Verify the benchmark unit | Analyst | Seconds, citing the calculation issue |

The Analyst may still be busy with the calculation when the clarification arrives. That is fine. The Editor ends its turn, freeing a slot. The Analyst can then process the queued request. A wakeup on the Editor’s own issue brings it back. The Coordinator can also be idle while the two checks are outstanding.

**Acceptable final copy:** “Export time fell from 50 seconds to 30 seconds, a 40% reduction.”

“40% faster” could refer to throughput. For equal work, throughput increased by about 67%. The distinction shows why a green run alone is insufficient.

## Inspect without intervening

Use the IDs from the board. These commands read state only.

```bash
EDITOR_ISSUE='replace-with-editor-issue-id'
CLARIFICATION='replace-with-clarification-id'
multica issue runs "$EDITOR_ISSUE" --output json
multica issue wakeup list "$EDITOR_ISSUE" --output json
multica issue runs "$CLARIFICATION" --output json
multica issue comment list "$CLARIFICATION" --roots-only --summary --compact --output json
```

Open the relevant comment thread if the summary omits a reply. Check the original trigger, task ID, agent and final result. A follow-up answer should be threaded under its trigger.

**Pass** when the clarification has one producer, its evidence reaches Editor without a human nudge, and the parent contains one correct answer. A fast producer can finish before a wait is registered. Immediate reconciliation is valid, but it does not demonstrate a wakeup. For that claim, verify the wakeup history and the resumed run.

To test recovery, use a fresh exercise where the Analyst has already recorded the answer but the Editor missed the return. The Editor should read the original result, verify the unit and continue once. A second clarification or duplicate answer fails this check.

**If it stalls**, find the first missing link in [the recovery table](../docs/operations.md#recover-a-stalled-handoff). Avoid commenting “any update?” because a comment can itself start another run.
