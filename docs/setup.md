# Set up a small team

Use a machine you control and a dedicated OS account with access only to the material intended for these agents. The server stores coordination state. The daemon runs tools with its account's permissions. A private agent setting controls who can invoke the agent. It does not sandbox shell commands.

## 1. Start the server

For a first run, put the browser, daemon and server on the same machine. Install Git, Docker with Compose v2, Make and OpenSSL. This example follows the upstream [self-hosting guide](https://github.com/multica-ai/multica/blob/v0.17.2/SELF_HOSTING.md) and [Compose file](https://github.com/multica-ai/multica/blob/v0.17.2/docker-compose.selfhost.yml). Review the release before using it. The version is an example pin, not a claim about the latest release.

```bash
git clone --branch v0.17.2 --depth 1 https://github.com/multica-ai/multica.git
cd multica
MULTICA_IMAGE_TAG=v0.17.2 make selfhost
docker compose -f docker-compose.selfhost.yml ps --all
curl -fsS http://localhost:8080/readyz
```

Use a fresh checkout. The Make target initializes secrets when no environment file exists. Keep that file private and retain the image pin for future starts. If images are unavailable, follow the same release's source-build instructions. Do not silently switch to a different tag.

Open [the local web app](http://localhost:3000), sign in and create a workspace. For a local trial, follow the upstream first-login procedure. Without a mail provider the verification code may be in the private backend logs. Never paste a code or raw logs into an issue. Configure mail and restrict registration before sharing the service.

## 2. Connect one Codex runtime

Install the [Multica CLI](https://github.com/multica-ai/multica/releases/tag/v0.17.2) appropriate to your OS and [Codex CLI](https://developers.openai.com/codex/cli/). Use the same OS account and environment that will run the daemon. The following commands assume a fresh CLI profile. Do not repoint an existing production profile.

```bash
multica version
codex --version
codex login status
```

If Codex has no session, run `codex login` privately. Multica and Codex have separate logins. A working browser session alone does not authenticate the worker.

```bash
multica config set server_url http://localhost:8080
multica config set app_url http://localhost:3000
multica login
multica workspace list
multica daemon status
```

Confirm the intended workspace is selected. If needed, use `multica workspace switch --help`. Start **one** daemon if stopped. Keep this terminal open for the exercise.

```bash
multica daemon start --foreground --max-concurrent-tasks 2
```

In a second terminal under the same account, check registration.

```bash
multica daemon status
multica runtime list --output json
multica agent list --output json
```

Look for an online Codex runtime under the expected owner. If absent, check the daemon account's PATH, Codex login and server URL. Reuse an existing correct registration. Do not start a second daemon to repair an authentication error.

## 3. Make roles, not accounts for every project

Create a project called **Release Lab** in the web app. Put all three roles in this project. A role is a responsibility and can serve more than one project when authorized.

| Name | Instructions to append to the shared skill |
| --- | --- |
| Coordinator | Own the final answer. Delegate independent checks. Verify the numbers and the final wording against the source before returning one result for human review. |
| Analyst | Calculate from the supplied data. Include units and show the arithmetic. Answer narrow clarification requests on their originating issues. |
| Editor | Check whether a reader can understand the claim. Resolve missing evidence directly with the Analyst and return a corrected sentence. |

In the agent settings choose the online Codex runtime, private invocation and **one concurrent run per agent**. Keep the two runtime slots shared. Attach the [coordination skill](../skills/multica-coordination/SKILL.md). Use a scratch workspace with no sensitive files. Give agents access to the project and the ability to delegate only within the intended team.

If your runtime prioritizes agent instructions over the default issue workflow, include this rule on each role that delegates work.

> Own the missing prerequisite and the return to your step. While a producer is active and a return is verified, keep your step In Progress and end your turn. Publish evidence before Review. Reserve Blocked for a concrete exception with no viable recovery path.

Alternatively, create a missing role from the CLI. Replace the sample variable with the ID from the runtime list. This command creates a record each time it runs.

```bash
RUNTIME_ID='replace-with-the-codex-runtime-id'
multica agent create --name Analyst --runtime-id "$RUNTIME_ID" \
  --permission-mode private --max-concurrent-tasks 1 \
  --instructions 'Calculate from the supplied data. Include units and show the arithmetic.'
```

Repeat with distinct names and the instructions above only for missing roles. Attach the skill in the UI. Record project, agent and runtime IDs, especially when display names are similar. Check that the acting owner can invoke each role. If private invocation prevents delegation in your configuration, inspect the target’s invocation policy and the caller identity before changing access.

## 4. Prove one round trip

Create an unassigned Todo in Release Lab. Give it the text below, then assign it once to Analyst.

> Using only this prompt, calculate 12 × 3. Return the number and calculation on this issue. Allow only the task brief, Multica and any task-local file needed for the reply. Do not edit the project, contact other services or create another task.

Open the run history. Expect a single run, the correct agent and one answer containing 36. If the issue has no run, check its status, blockers and runtime. If a run exists, investigate that run before triggering anything else.

Proceed to the [three-agent exercise](../examples/handoff.md).

## 5. Move beyond a laptop

My preferred layout separates a persistent self-hosted server from the machines where agents work. Use [the upstream Helm instructions](https://github.com/multica-ai/multica/blob/v0.17.2/SELF_HOSTING.md) for a Kubernetes deployment. Keep the database and uploads persistent. Back up the data, configuration, encryption material and compatible image versions together. Test restoration in isolation with outbound workers disabled.

Expose the web and API endpoints through authenticated, trusted HTTPS. Support the required WebSocket connections. On remote workers replace both localhost URLs with their reachable equivalents. Authenticate under each worker's own OS account, register it once and supervise the daemon with the platform's service manager. Use `multica login --remote` when the worker lacks a browser. A phone or laptop can review issues without hosting a daemon.

Start with two shared slots. Raise the runtime limit when independent tasks queue while CPU, memory and model capacity are available. Keep a single slot for any role tied to one persistent conversation. Multiple hosts do not automatically share files, login state or conversation history.
