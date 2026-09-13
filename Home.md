# Plum

Self-hosted QA platform for teams doing manual **and** automated testing. A full test-case repository sits alongside a ready-to-use [Playwright](https://playwright.dev) or [Cucumber](https://cucumber.io) automation environment.

Each project picks **Playwright or Cucumber** when it is created, and that choice is permanent. Run tests from the CLI, the web UI, or an AI agent over MCP; track manual test runs; view session replays and export reports; schedule jobs; get Discord / Slack notifications; or hand a project to a chat [[AI Agent]] that drives a real browser, writes tests, and opens pull requests.

- **Package:** [`plum-e2e` on npm](https://www.npmjs.com/package/plum-e2e)
- **Source:** <https://github.com/silverlunah/plum>
- **License:** MIT

---

## Getting started

| Guide | What it covers |
| --- | --- |
| [[Installation]] | Node/Docker requirements, `npm i -g plum-e2e`, the CLI-only path vs. the server |
| [[Setting Up the Server\|Setting-Up-the-Server]] | `plum server start`, ports, local vs. production, reverse proxy, first-user setup |
| [[Setting Up Nodes\|Setting-Up-Nodes]] | Runner nodes, the registration secret, start-on-boot, managing nodes |

## Writing and running tests

| Guide | What it covers |
| --- | --- |
| [[Writing Tests\|Writing-Tests]] | The scaffold, `test.step`, page objects (optional), `plum create-test` / `create-step` |
| [[Running Tests Locally\|Running-Tests-Locally]] | `npx playwright test` / `npx cucumber-js`, tags, workers, browsers, debugging |
| [[Migrating an Existing Repo\|Migrating-an-Existing-Repo]] | Adopting a Playwright or Cucumber repo you already have, `plum migrate` |
| [[Projects]] | One organisation, many projects, the framework choice, on-disk layout, tests folder |

## Using the platform

| Guide | What it covers |
| --- | --- |
| [[Roles and Access\|Roles-and-Access]] | Owner / admin / user, per-project membership, what each role can reach |
| [[Google Sign-In\|Google-Sign-In]] | Turning on Google sign-in, the OAuth client, the redirect URI, disabling password login |
| [[Test Repository\|Test-Repository]] | Suites and cases, structured steps, collaborative test runs, linking automation by tag |
| [[Reports and Session Replay\|Reports-and-Session-Replay]] | The report page, DOM session replay, the step rail, the element inspector, export |
| [[Retrying Flaky Tests\|Retrying-Flaky-Tests]] | The max-retries setting, how retries work per framework, the flaky badge |
| [[Integrations]] | Discord & Slack webhooks, the REST trigger endpoint for CI |
| [[AI Agent]] | Connecting Claude/OpenAI + GitHub, starting a session, the sandbox, AI Analyze on a report |
| [[API & MCP\|MCP-Integration]] | Minting a key, using it for CI or an MCP client, the tools, `(MCP)` attribution |
| [[Activity Logs\|Activity-Logs]] | The audit feed, MCP attribution, retention |
| [[Backup]] | Instance-level database backup, the schedule, an S3-compatible target |

---

## The shape of an install

- **Server stack** (Docker Compose): PostgreSQL, an Express + Socket.io backend on **3001**, and the SvelteKit UI served by `adapter-node` on **3002**. One machine runs this for the team.
- **Runner nodes**: bare `node` processes (not containers) that register with the server and run dispatched jobs. Optional; the server has a built-in runner.
- **Projects**: each has its own `projects/<slug>/tests/` folder with its own `package.json`, runner config, and example tests, in the exact layout a standalone `plum init` produces.

You never need Docker or the server to write tests or run a node. See [[Installation]].
