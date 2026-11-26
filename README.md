# AICompare Cli

AICompare Cli is the single shared browser bridge for WorkBuddy, OpenClaw, Hermes, and other local Agent runtimes. It opens AI Compare in the user's existing Chrome profile and waits for structured per-site results on a localhost callback.

The package is intentionally agent-neutral. Agent adapters select their caller identity with `--source`; users do not need separate folders for each Agent.

## Install

```bash
npm install -g ai-compare-cli
```

Install AI Compare in the same Chrome profile and sign in to the AI sites you plan to use. The Chrome Web Store extension id is `dkhpgbbhlnmjbkihoeniojpkggkabbbl`.

Install the local WebBridge daemon from GitHub:

```bash
curl -fsSL https://raw.githubusercontent.com/taoAIGC/AICompare_Bridge/main/install.sh | bash
```

The daemon listens only on `127.0.0.1:10087` and does not require an external domain.

The GitHub URL is intentionally pinned to the bridge repository's `main` branch. For production, publish a GitHub Release and change `AICOMPARE_GITHUB_REF` to a release tag so installation is not affected by future source changes.

## Development verification

Load this repository as an unpacked Chrome extension, then run:

```bash
ai-compare --mode gui --source workbuddy --query "你好世界" --sites "ChatGPT,Gemini"
```

`--source` is only a caller label. Any agent runtime (Codex, Claude Code, WorkBuddy, Hermes, OpenClaw, …) can pass its own name. The opened extension URL always carries `agent=1`, which is what tells the extension this run came from an agent client — no per-client branching is needed inside the extension.

For OpenClaw or Hermes compatibility, the same command works with `--source openclaw`. The opened extension URL also carries `bridge_callback` and the legacy `openclaw_callback`; both are read.

For most agent runtimes, use the daemon command:

```bash
aicompare-webbridge search --query "你好世界" --sites "ChatGPT,Gemini"
```

The daemon accepts an optional `source` field in its `/command` payload to label the caller; it defaults to `webbridge`.
With an extension build that supports `agent_close_tab`, a GUI search closes only the compare tab opened for that CLI run after the final callback is delivered. This does not affect `--open-only`, ordinary extension tabs, or scheduled-task pages.

## Create a task

Create a one-time task that starts immediately:

```bash
aicompare-webbridge task create --query "北京天气" --sites "豆包,元宝" --mode immediate
```

Create a daily task at a local clock time:

```bash
aicompare-webbridge task create --query "北京天气" --sites "豆包,元宝" --mode scheduled --time 09:00
```

The command opens the extension's task page and returns after the extension confirms that it saved the task. Its JSON includes a `task_id`; the Bridge then receives execution results (`ok`, `partial`, `failed`, or `blocked`) from the extension.

Wait for an immediate task's final result during creation:

```bash
aicompare-webbridge task create --query "北京天气" --sites "豆包,元宝" --mode immediate --wait
```

Or wait later by task ID:

```bash
aicompare-webbridge task wait task_<id>
```

For a daily scheduled task, use `task wait <task_id>` when you want the CLI to remain open until its next run finishes. The Bridge daemon must remain running to receive the completion callback. Scheduled tasks use the extension's local-time alarm and Chrome must be running when due.

When the extension task page is already open, subsequent task creations reuse that tab and close the newly opened duplicate.

## Packaging note

The WorkBuddy Connector assets are `connector-meta.json`, `cli.json`, `skills/`, and `icon.png`. They are packaged with the npm CLI. Before submitting to the WorkBuddy Connector market, publish the npm package and then upload this directory as the Connector asset bundle.

## Publish

```bash
cd "AICompare Cli"
npm login
npm publish --access public
```

The package name is `ai-compare-cli`. It was available on npm during packaging; publish promptly because an availability check does not reserve the name.
