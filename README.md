# Multica + Codex · A practical guide to autonomous handoffs

Give one agent a goal. Let two specialists work in parallel. When one gets stuck, it asks the right specialist for the missing fact, finishes its turn, and comes back when the answer is ready. You get one result to review.

This is how I organize a self-hosted team. The part that made the biggest difference was **deciding who resumes the work before anyone starts waiting**.

[Set up the workspace](docs/setup.md) · [Run the three-agent exercise](examples/handoff.md) · [Install the skill](#install-the-skill) · [Recover a stalled handoff](docs/operations.md)

```mermaid
flowchart TD
    H["You · goal and acceptance criteria"] --> P["Coordinator · parent issue"]
    P --> A["Analyst · check the numbers"]
    P --> B["Editor · check the wording"]
    B --> C["Analyst · supply the missing unit"]
    C -->|"Verified answer wakes Editor"| B
    A -->|"Evidence"| P
    B -->|"Revised sentence"| P
    P -->|"One decision with both results"| H
```

The example is intentionally small. It exercises a real dependency without touching a repository, deploying a service or buying anything. Running agents still uses your model allowance.

## How I divide the work

| Decision | My default | Why |
| --- | --- | --- |
| Who owns the result? | One coordinator on the parent and one owner per child | Every unfinished step has someone responsible for resuming it. |
| What can run together? | Independent issues, separate branches or worktrees | One person editing a branch need not stall an entire project. |
| What waits? | A real prerequisite, with a named producer and a return event | Dependencies carry the wait while agents are idle. |
| How do I avoid collisions? | One active task per specialist, several specialists per runtime | A busy specialist keeps its context. Other specialists keep moving. |
| When do I intervene? | A real decision outside delegated authority, or final review | The specialist handles routine failures and follows up itself. |
| How do I know it worked? | Check the task-linked result against the actual artifact | A completed run can still report a blocker. |

## What you can reproduce

**Stock Multica** handles the issue board, roles, runtimes, dependencies, wakeups and result history. Codex does the work. Start with one private workspace, one project and three agents on the same runtime. No extra workflow engine is required for the exercise.

**An optional integration** connects assignments to pre-existing Codex conversations. I use it for live visibility and continuity. A normal Multica installation does not automatically adopt your open conversations. This repository includes the [interface and recovery design](docs/operations.md#existing-codex-conversations), without the environment-specific connector. The example works without it.

## Install the skill

Read [SKILL.md](skills/multica-coordination/SKILL.md) first. It teaches an agent how to choose a launch path, return from a blocker and avoid duplicate work. It grants no permissions.

- **Multica** — Create a workspace skill named `multica-coordination` using the Markdown body below the YAML header. Attach it to the three agents. If your release lacks skill assignment, paste the body into each agent’s instructions.
- **Codex** — From a local copy of this repository, copy the folder into the target project's skill directory. Keep existing skills intact.

```bash
mkdir -p .agents/skills
test ! -e .agents/skills/multica-coordination &&
  cp -R skills/multica-coordination .agents/skills/
```

Check skill discovery in a new session. If the agent already receives the skill through Multica, one copy is enough.

## Where to start

1. [Bring up the server and connect Codex](docs/setup.md). Check a single read-only result.
2. [Run the release-note exercise](examples/handoff.md). Look for a real return event and one answer per task.
3. [Adapt the operating rules](docs/operations.md). Increase concurrency only where it reduces elapsed time.

This is an independent field guide. Examples use invented roles and data. Upstream references are linked beside the setup steps.
