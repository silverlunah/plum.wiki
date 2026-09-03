# Writing Tests

A project runs on **one** framework, chosen at creation ([[Projects]]). The scaffold, the folder layout and the way you write a test all follow from it.

## The `.env`

Every test folder has a `.env` (copied from `.env.example`):

```
BASE_URL=https://your-app.example.com
IS_HEADLESS=true
```

`BASE_URL` is the app under test. Set `IS_HEADLESS=false` to watch the browser while you work locally. On the server, runs are always headless.

## Tags

Plum selects tests **by tag**, so every test needs one.

- `@TS-001` — a **suite** tag (one per file, on `Feature` / `describe`)
- `@TC-001` — a **case** tag (one per scenario / test)
- Add your own freely: `@smoke`, `@slow`, `@regression`…

A tag expression can be `@TC-001`, `@TC-001 or @TC-002`, `@smoke and not @slow`. The same expression works from the run bar, the CLI, and MCP.

The suite/case tags are also how the [[Test Repository|Test-Repository]] links a manual case to its automation: a repository case tagged `@TC-014` shows the latest verdict from the automated test with the same tag.

---

## Cucumber projects

```
projects/<slug>/tests/
  cucumber.js            yours: paths, requires, formatters
  features/              Gherkin .feature files
  step_definitions/      TypeScript step implementations
  pages/                 page objects (optional)
  utils/                 browser setup, hooks, helpers — Plum's recording lives here
  .env                   BASE_URL, IS_HEADLESS
  package.json           this project's own dependencies
```

**Feature file** — the spec and the test at once:

```gherkin
@TS-001
Feature: Demo Sauce Login

  Background:
    Given I am in Demo Sauce Login page

  @TC-001
  Scenario: User can log in with valid credentials
    When I enter "standard_user" in username field
    And I click on the login button
    Then I should be navigated to the products page
```

**Step definitions** map each line to code. Keep them thin:

```ts
import { When } from '@cucumber/cucumber';
import { LoginPage } from '../pages/LoginPage';

When('I enter {string} in username field', async (username: string) => {
  await LoginPage.iEnterUsername(username);
});
```

Steps are re-usable across every feature file — don't duplicate them. Files can be named anything inside `step_definitions/`.

**Page objects** hold the messy browser code. The scaffold's are static and drive the shared page via `page()`:

```ts
import { page } from '../utils/browser';

export class LoginPage {
  static async iEnterUsername(username: string) {
    await page().fill('#user-name', username);
  }
}
```

**`utils/`** — `browser.ts` owns the browser and the [session recording](Reports-and-Session-Replay); `hooks.ts` wires Cucumber's `Before` / `BeforeStep` / `After` to it. Leave the Plum-owned parts of `hooks.ts` alone; add your own hooks below them. `constants.ts` / `utils.ts` are yours to edit or delete.

### `plum create-step`

Interactively adds a `Given` / `When` / `Then` to a step-definition file. It asks which page the step uses; choose an existing page, **+ New Page**, or **None — inline the step** to get a `// TODO: implement` body and no page wiring. Inline and page-backed steps can share one file.

---

## Playwright projects

```
projects/<slug>/tests/
  playwright.config.ts   yours: browsers, timeouts, traces, reporters
  specs/                 *.spec.ts test files
  pages/                 page objects (optional)
  fixtures/pages.ts      your page-object fixtures
  fixtures/plum.ts       session recording — Plum's, leave it alone
  .env                   BASE_URL, IS_HEADLESS
  package.json           this project's own dependencies
```

**Spec file** — import `test` from `fixtures/pages.ts` (or from `fixtures/plum.ts` if the spec uses no page objects):

```ts
import { test } from '../fixtures/pages';

test.describe('Demo Sauce Login', { tag: '@TS-001' }, () => {
  test('User can log in with valid credentials', { tag: '@TC-001' },
    async ({ login, homepage }) => {
      await test.step('I enter "standard_user" in username field', () =>
        login.iEnterUsername('standard_user'));
      await test.step('I click on the login button', () =>
        login.iClickOnTheLoginButton());
      await test.step('I should be navigated to the products page', () =>
        homepage.iShouldBeNavigatedToTheProductsPage());
    });
});
```

**`test.step(name, fn)`** is Playwright's own, nothing of Plum's. Each one becomes a row in the [report step rail](Reports-and-Session-Replay) that the session replay can scrub to, including steps you put in a `beforeEach`. Without any, a run still passes or fails correctly, it just has no per-step breakdown. Cucumber gets its steps from Gherkin instead.

Tests inside one file are spread across workers by `fullyParallel: true`, which the scaffolded config already sets, so nothing needs adding per spec. They therefore run in any order in separate browsers and must not depend on one another.

**Page objects** are instance classes taking a `Page`:

```ts
import { Page } from '@playwright/test';

export class LoginPage {
  constructor(private readonly page: Page) {}
  async iEnterUsername(username: string) {
    await this.page.fill('#user-name', username);
  }
}
```

Register each in **`fixtures/pages.ts`** so specs pull it from the test callback:

```ts
export const test = base.extend<{ login: LoginPage }>({
  login: async ({ page }, use) => { await use(new LoginPage(page)); },
});
```

---

## `plum create-test`

Scaffolds a new test in the current project's framework:

```bash
plum create-test                     # prompts for a name
plum create-test --name Checkout     # scriptable
plum create-test --name Checkout --page   # also scaffold a page object
```

It asks **"Also scaffold a page object?"** — default **no**. Decline and you get a self-contained test with inline `// TODO`s; pass `--page` (or `--no-page`) to skip the prompt. A Cucumber run produces `.feature` + `Steps.ts`; a Playwright run produces `.spec.ts`.

## Extra dependencies

Add libraries to the **project's own** `tests/package.json`, not to Plum. `tests/tsconfig.json` is generated so an editor resolves `@playwright/test`, `@cucumber/cucumber`, etc. against the shared toolchain.

## Debugging

Set `IS_HEADLESS=false` in `.env` and run a single tag locally — see [[Running Tests Locally|Running-Tests-Locally]]. On the server, use [session replay](Reports-and-Session-Replay): it records the DOM at every moment, so you can scrub back to the exact state at a failed step.
