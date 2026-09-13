# AI Agent

An AI agent (Claude or OpenAI) that chats with you, drives a real Playwright browser, authors test cases, runs them on your existing nodes, and opens a pull request with what it found — it never pushes to your repo's default branch or merges anything itself.

## Connecting it

**Settings → Integrations → AI** (owner only, instance-wide — every project shares these keys):

| Field | Notes |
| --- | --- |
| **Anthropic API key** | Enables Claude sessions, including live browser control. |
| **Anthropic model** | Defaults to `claude-sonnet-5` if left blank. |
| **OpenAI API key** | Enables OpenAI sessions. No browser control (see [Provider differences](#provider-differences) below). |
| **OpenAI model** | Defaults to `gpt-5` if left blank. |

A blank key field on save means "leave unchanged," never "clear it" — there's no way to unset a key from the UI once it's saved.

**Settings → Integrations → GitHub** (owner only) holds a single fine-grained **Personal access token**, `repo` scope plus `Administration: write` if you want Plum to create new repos for you. This is the same token used for [[connecting a project's repo|Projects]].

Below the org-wide keys, **Settings → Integrations → AI** also has two per-project fields (owner, or an admin on the project):

- **Personality & tone** — free text, e.g. "Be terse. Ask before deleting a test."
- **Coding conventions** — free text describing how this repo likes its tests written; injected into the agent's system prompt for every session on this project.

## Starting a session

The **AI** tab in the top nav. Pick a provider (only ones with a key connected are offered), give the session a title, and choose which node(s) the agent's own test runs are allowed to use — same picker as the run bar, defaults to the built-in runner.

Every session works inside an isolated git worktree: a fresh clone of the project's connected GitHub repo, on its own branch. This is the actual sandbox boundary, enforced server-side in the agent's file tools — not something the prompt has to be trusted to honor. The agent can read/write files, run `git diff`/`commit`/`push`, dispatch a test run through the normal node/queue infrastructure, and open a pull request. It cannot push to the repo's default branch or merge anything.

A session needs the project to have a [[connected GitHub repo|Projects]] — there's nowhere to open a PR against otherwise.

### Provider differences

| | Claude (Anthropic) | OpenAI |
| --- | --- | --- |
| Browser control | Yes, via Playwright MCP | No |
| Session continuity | One browser stays open for the whole session — a login in message 1 is still there in message 10 | Each message is a fresh call |

### The Browser panel

There is **no live video** of the agent's browser — only screenshots, taken by the agent itself. It's steered to take one after a navigation or action whose result isn't obvious from a page snapshot alone, and always when you ask to see the page. The panel shows the most recent one from the current session. OpenAI sessions don't get this panel at all, since they have no browser tool.

### Privacy

An AI session's chip is visible to every project member in the bottom bar (so people can see what's running), but only its creator (or an owner/admin) can open it and read the transcript — everyone else sees it locked. This mirrors how the session itself is scoped: `GET`/`POST` on a session 403s for anyone else.

## AI Analyze

On a failing [[report|Reports-and-Session-Replay]], the **AI Analyze** button (next to Export) starts a session seeded with that report and kicks the agent off automatically — no typing required. It calls a dedicated tool first that returns the report's failures plus each one's recent pass/fail history (matched by the same `@TC-xxx` tag your automated tests already carry), so it can tell a flaky test from a real regression before touching anything. It only opens a PR if it actually finds something to fix.

## Env var overrides

The bottom bar's env-override control (the sliders icon next to the browser picker) applies `KEY=VALUE` lines on top of the project's own `.env`, for the next run only — same layering the AI agent's own `run_tests` tool uses. A handful of interpreter-level variable names (`NODE_OPTIONS`, `PATH`, `LD_PRELOAD` and similar) are always rejected, from either surface, since they'd reach Plum's own process rather than just the test under it.

