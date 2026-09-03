# Migrating an Existing Repo

You already have a Playwright or Cucumber suite. You do not need to rewrite it, restructure it, or move your specs into a Plum scaffold.

Run `plum migrate` and it tells you what is left.

```bash
plum migrate                 # inspect ./tests, or the current folder
plum migrate path/to/e2e     # inspect a specific folder
plum migrate path/to/e2e --write
```

Without `--write` nothing is touched. With it, Plum applies only the mechanical parts and tells you to check `git diff` before committing.

---

## Put the repo where Plum can see it

Plum bind-mounts one tree into its container: `projects/`. Your tests have to live under it.

```
plum/
└─ projects/
   └─ <slug>/          ← your repo, cloned here
      ├─ package.json
      ├─ apps/…
      └─ e2e/          ← your tests
```

Then set **Settings → Project → Tests folder** to the subpath (`e2e`). It is always relative to `projects/<slug>/`; absolute paths and `..` are rejected. A project with a custom tests folder is never scaffolded, so your layout is left alone.

Nesting is fine. A monorepo works, and dependency resolution walks up, so a root `node_modules` is found from a nested tests folder. If your tests folder has no `package.json` of its own, Plum uses what the repo above installed.

---

## What Plum does for you

- **Results.** The report format is passed on the command line (`--reporter=list,json` for Playwright, `--format json:…` for Cucumber). Your config needs no reporter entry.
- **Browsers.** `--project` is only passed when your config declares a project by that name, so a config with `Desktop Chrome` or no projects at all still runs.
- **Dependencies.** Installed from your tests folder's `package.json` before a run, or inherited from the repo root.
- **Recording files.** `plum server restart` fills in the session-recording files your framework needs and nothing else: `fixtures/plum.ts` for Playwright, `utils/browser.ts` and `utils/hooks.ts` for Cucumber. Existing files are never overwritten, and `package.json` / `tsconfig.json` are skipped when the repo above already declares them.

---

## Playwright: the one edit

Session replay needs `test` to come from Plum's fixture, because overriding the browser context is the only way to inject the recorder. Everything else stays vanilla: `expect`, `Page`, `Locator`, `test.step`, `test.describe`, your own fixtures, your config.

**If your specs import `@playwright/test` directly,** `plum migrate --write` rewrites them:

```diff
- import { test, expect } from '@playwright/test';
+ import { expect } from '@playwright/test';
+ import { test } from '../fixtures/plum';
```

It handles member splitting, aliases (`test as pwTest`), nested folders, and is idempotent. Anything it cannot parse safely (a namespace import, `require()`) is reported rather than guessed at.

**If you already have your own fixtures**, which most mature repos do, do not rewrite your specs. Change the base of your own fixture file, one line, and every spec keeps its current import:

```diff
  // tests/fixtures/test.ts
- import { test as base } from '@playwright/test';
+ import { test as base } from './plum';
  export const test = base.extend<{ login: LoginPage }>({ … });
```

`plum migrate` detects which of the two cases you are in and tells you.

### Steps

Use Playwright's own `test.step` and the report shows a row per step:

```ts
await test.step('open the store', async () => { await page.goto('/'); });
```

`plumStep` from the fixture does the same thing and additionally marks the replay timeline, so the step rail can scrub to each step. Native steps are enough for the report; `plumStep` is worth it where you want replay scrubbing.

---

## Cucumber: the config edits

Cucumber has no fixture equivalent, so recording is wired through hooks, which your `cucumber.js` has to load.

1. **Require the hooks.** `plum migrate --write` copies `utils/hooks.ts` and `utils/browser.ts` in, but only your config can load them:

   ```diff
   - require: ['steps/**/*.ts'],
   + require: ['steps/**/*.ts', 'utils/hooks.ts'],
   ```

2. **Honour the browser choice.** Plum passes the selected browser as `BROWSER`. If your launch code hardcodes `chromium.launch()`, the picker in the UI does nothing, whatever the report says. Read it:

   ```ts
   const name = (process.env.BROWSER || 'chromium').toLowerCase();
   ```

3. **Set `retry: 0`.** Plum re-runs failed scenarios itself using the project's max-retries setting. A retry in your config compounds with it.

---

## Tags

Tags are only needed to link automation to Test Repository cases and to run a single case from the UI. Plain runs and reports work untagged.

Give every test or scenario its own tag. Tags are identities: two tests sharing one cannot be told apart in a report or matched to separate cases. A Cucumber `Scenario Outline` shares its tag across every row.

```ts
test('User can log in', { tag: '@TC-001' }, async ({ page }) => { … });
```

```gherkin
@TC-001
Scenario: User can log in
```

---

## Checklist

| | Playwright | Cucumber |
|---|---|---|
| clone under `projects/<slug>/` | yes | yes |
| set the tests folder in Settings | yes | yes |
| restart once so Plum adds its files | yes | yes |
| reporter / format in your config | not needed | not needed |
| browser project names | not needed | not needed |
| import `test` from the fixture | **one line per file, or one line total** | n/a |
| load the hooks in your config | n/a | **one line** |
| read `BROWSER` in your launch code | n/a | if you want the picker to work |
| `retry: 0` | n/a | recommended |
| tags | only for Test Repository linking | only for Test Repository linking |

Run `plum migrate` at any point to see where you stand.
