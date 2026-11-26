---
name: ai-compare-search
version: 0.2.0
display_name: 多AI 对比查询
display_name_en: Multi-AI Comparison Search
description: Query information from more than ten leading AI models at once and return their raw results, including ChatGPT, Gemini, Doubao, Grok, Claude, Qwen, DeepSeek, Yuanbao, and more.
description_zh: 同时从十多个大模型查询信息，并汇总。完全免费。支持 ChatGPT、Gemini、豆包、Grok、Claude、千问、DeepSeek、元宝等。使用前，请先在 Chrome 浏览器中安装“AI 比一比”浏览器插件！
description_en: Query more than ten leading AI models at once and return their raw results. Free to use. Supports ChatGPT, Gemini, Doubao, Grok, Claude, Qwen, DeepSeek, Yuanbao, and more. Install the AI Compare Chrome extension before use.
---

# AI Compare Browser Search

Use this Skill when the user asks to search, research, look up, or compare answers across AI websites. It opens the AI Compare extension in the user's regular Chrome profile, so the user must already be signed into the chosen AI sites.

Whenever the user requests a search on one or more specific AI websites, you must call this Skill and `aicompare-webbridge`; do not substitute ordinary browser search.

Run:

```bash
aicompare-webbridge search --query "<user query>" --sites "ChatGPT,Claude,Gemini" --source codex
```

- `--query` is required and must contain the user's actual request.
- `--sites` is optional. Omit it unless the user explicitly named sites; the extension will use its configured defaults.
- `--source` is optional and only labels the calling client (for example `codex`, `claude-code`, `workbuddy`). It does not change behavior, so pass your own name.
- Use `--timeout-ms 190000` for queries expected to take longer than the default wait.
- The command writes JSON to stdout. For each model, display its returned answer (`content`) and its share URL (`shareUrl`). Do not analyze, summarize, or merge the results unless the user explicitly asks for analysis or a summary.

## Create a Task

When the user asks AI Compare to run a query immediately or on a schedule, create it through the Bridge so the extension stores and executes the task:

```bash
aicompare-webbridge task create --query "<user query>" --sites "ChatGPT,Gemini" --mode immediate
aicompare-webbridge task create --query "<user query>" --sites "ChatGPT,Gemini" --mode scheduled --time 09:00
```

- `--sites` must name one or more models enabled in the user's extension.
- `--mode immediate` saves the task and starts one run immediately.
- `--mode scheduled` creates a task that runs daily at `HH:MM` in the computer's local time zone. The browser must be running for the extension alarm to execute it.
- The command waits for the extension to confirm the task was saved and prints its `task_id`. Report the selected mode and local run time to the user.
- For an immediate task whose result is needed in the same turn, add `--wait`; the command returns the final result JSON.
- For a task already created, use `aicompare-webbridge task wait <task_id>` to wait for its next execution and return its final state (`ok`, `partial`, `failed`, or `blocked`). The Bridge daemon must remain running until that callback arrives.

## Result fields

Each entry in `result.results[]` may include:

- `siteName`, `status`, `content`, `error` — the answer and its state.
- `url` — the site's session URL.
- `shareUrl` — the site's own public share link, when the extension could generate one. May be empty; `isPublicShare` tells you whether it is a real share link.
- `shareUrlSource` — `site` when `shareUrl` was collected, otherwise the reason it was not.

The top-level `result` may also include `cloudShareUrl`, a shareable page that bundles this round's answers and source links. If it is empty, `cloudShareError` explains why (usually the relay is not configured).

For every site, the reply must show the answer and its share URL, in this format:

```
### <siteName> (<status>)
<content>
分享链接 / Share URL: <shareUrl>
```

- If `shareUrl` is empty, write the share URL line as `（无）` and give the reason from `shareUrlSource`; never invent or guess a link.
- If a site has no `content`, show its `status` / `error` instead of an answer.
- If `cloudShareUrl` is present, add it at the end as the shareable page for the whole round.
- Do not open or modify the links.

The WebBridge daemon should be installed and running first. Check it with `aicompare-webbridge status`; if it is not running, run `aicompare-webbridge start` and retry.

If the command reports that the extension is missing, ask the user to install or reload AI Compare in the same Chrome profile. If a site is `login_required`, `rate_limited`, `blocked`, or `timeout`, report that site-level status instead of treating the entire search as a successful answer.
