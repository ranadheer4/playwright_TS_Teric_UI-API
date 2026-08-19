---
name: web-playwright-automation
description: Use this skill when creating, updating, debugging, or reviewing TypeScript Playwright web UI automation in repositories that use this shared framework pattern, including page objects, login/e2e/regression specs, role-based browser sessions, storageState setup, selectors, test data, real-browser validation, and Playwright execution commands.
---

# Playwright Web Automation

## Purpose

Build reliable browser automation that follows the current repository's Playwright TypeScript framework. Prefer the existing Page Object Model, shared environment helpers, role-based storage states, test data conventions, and Playwright project naming from the repository.

## First Read

Use this skill file as the primary source of truth for web automation framework conventions during normal testcase generation. Do not perform a full framework review for every request.

For normal web testcase generation, do only lightweight verification when needed:

- Read the closest existing page object in `page-objects/` and the closest spec under `tests/e2e/` or `tests/regression/` when a similar feature exists.
- Read `tests/data/testData.ts` or the closest feature fixture only when adding or reusing UI test data.
- Read `tests/util/index.ts` only when route constants, base URLs, roles, or credential lookup are unclear.
- Read `playwright.config.ts` only when project name, storage state, setup dependency, `testMatch`, or execution behavior is unclear.
- Read `tests/global.setup.ts` only when auth/session setup behavior is unclear or a logged-in spec lands on login unexpectedly.

Perform a full framework review only in these cases:

- During the bi-weekly skill refresh.
- Immediately after the user says the web framework changed.
- When tests fail due to framework mismatch, changed helper signatures, changed auth/session behavior, changed route helpers, or changed Playwright project configuration.
- When no similar page object/spec pattern exists and the correct local convention cannot be inferred.

For a full framework review, inspect:

- `playwright.config.ts` for configured projects, `testDir`, `testMatch`, storage states, retries, reporters, and setup dependency.
- `tests/global.setup.ts` for how browser sessions are created and saved.
- `tests/util/index.ts` for environment, role, base URL, credential, and route conventions.
- Existing page objects in `page-objects/`, especially login and the closest feature page object.
- Existing specs under `tests/e2e/` and `tests/regression/` that match the requested feature or role.
- `tests/data/testData.ts` and shared random-data helpers before adding new feature data.

## Framework Refresh Policy

- Refresh this skill against the real framework every two weeks by doing a full framework review and updating this file if paths, commands, helpers, validators, auth setup, project names, storage states, selectors, or conventions changed.
- If the framework changes before the bi-weekly refresh, update this skill immediately.
- Whenever this skill is updated, add a short entry to `Skill Improvements Log` in this file.
- During normal testcase generation, avoid rereading the full framework unless one of the full-review conditions in `First Read` applies.

## Framework Conventions

- Framework: `@playwright/test` with TypeScript.
- Imports should follow the repository's existing alias/path convention.
- Web base URL should come from the repository's existing environment/base-url helper.
- Environment selection should follow the repository's existing convention, such as `ENV=<env>` or npm scripts.
- Auth should use the repository's existing setup project, storageState files, credential helpers, and role conventions.
- Logged-in specs should rely on configured storage state; login-flow specs should exercise login directly.
- Page objects usually live in `page-objects/`.
- Web specs usually live under `tests/e2e/` or `tests/regression/` and should follow the repository's existing naming pattern, including `*.loggedin.spec.ts` when storage state is expected.

## Where To Put Tests

- Put new tests beside the closest existing e2e or regression tests for the same feature, role, or workflow.
- Use the repository's configured Playwright project for the target role/environment.
- Use logged-in spec naming only when the configured project provides storage state.
- Do not log in again inside logged-in specs unless the test explicitly verifies auth behavior.
- Add or update route constants only when the route is shared across tests.

## UI Coverage Planning Rules

When the user asks to generate web tests for a feature or flow, first build a page/flow-wise coverage plan from the prompt, existing UI patterns, and real browser observations when available.

For complex create/edit/view flows, consider separate or clearly scoped coverage for:

- navigation to the feature from the expected role/session
- required menu/sidebar/module entry points
- form section completion
- required and optional fields
- dropdown/autocomplete/date-picker/checkbox/toggle behavior
- file upload or document steps when applicable
- save/submit/next/back/cancel behavior
- loader and redirect behavior
- success toast or confirmation behavior when stable enough to assert
- created record search and table validation
- table columns, status chips, action buttons, filters, and pagination when relevant
- detail page or drawer validation
- tab/section validation for all data entered during the test
- negative validation for required fields and invalid formats when requested or low risk
- one full e2e flow that validates the business journey end to end

Do not stop at clicking through the flow. Assert user-visible outcomes and persisted data.

## Real Browser Validation

- For complex new UI flows, use Playwright MCP, Chrome, or the available browser tool to explore and validate the real app before or while coding when the user asks for browser validation or selectors are uncertain.
- Capture real selectors, labels, URLs, loading states, menu behavior, and post-submit navigation from the browser.
- Prefer browser-verified locators over guessed selectors.
- Use screenshots/traces/logs from failed runs to update the page object, not broad sleeps.
- If browser access is unavailable, continue with best local evidence and state that live validation could not be completed.

## Page Object Rules

- Put reusable UI behavior in `page-objects/{Feature}Page.ts`; keep specs focused on scenario flow and assertions.
- Constructor should accept `page: Page` and initialize stable locators once as readonly fields where possible.
- Use Playwright locators in this order when available: `getByRole`, `getByTestId`/`[data-testid]`, `getByLabel`, `getByPlaceholder`, stable text, CSS with stable attributes, then XPath only when no stable semantic selector exists.
- Wrap feature operations in intent-revealing methods, for example `navigateToFeature`, `fillBasicDetails`, `submitForm`, `searchRecord`, `verifyRecordInTable`, and `openDetails`.
- Use explicit assertions with `expect(locator).toBeVisible()`, `toHaveText()`, `toContainText()`, `toHaveValue()`, `toBeChecked()`, or `expect(page).toHaveURL()`.
- Prefer waiting for user-visible state, URL changes, network-backed rows, or loader disappearance over `waitForTimeout`.
- If a selector is fragile, localize it inside the page object instead of duplicating it in specs.
- Add page object methods only for behavior the test needs; avoid broad refactors unrelated to the requested flow.

## Material UI And Dynamic Controls

- For Material UI dropdowns, click the closed select, choose the option from the active listbox/menu, and wait for the menu/popover/backdrop to close before interacting with the next control.
- If a MUI backdrop intercepts clicks, close the active menu by selecting an option, pressing `Escape`, or waiting for the menu root/backdrop to be hidden before the next action.
- For autocompletes, type into the input, wait for options, choose the intended option by role/text, and assert the selected value.
- For date pickers, prefer the control's accessible input or spinbutton pattern proven by the real browser. Avoid plain `fill()` when the component ignores it.
- For multi-step wizards, assert the active/completed step state and wait for async loaders between steps.

## Test Data

- Use the repository's existing test-data convention for domain data and central feature fixtures.
- Generate unique records per test so tests can run in parallel.
- Use existing random data helpers or faker utilities for realistic names, emails, phones, addresses, dates, and unique identifiers.
- For large feature-specific UI data, prefer a focused fixture/util file if adding everything to central `testData.ts` would create noise; otherwise follow the existing project convention.
- Keep UI display role names separate from API/internal role keys.
- Avoid hardcoding real credentials or personally identifiable data in tests.

## Auth And Roles

- For login specs, use the repository's credential helper and login page object.
- For logged-in specs, rely on the Playwright project storage state from configuration.
- Refresh setup with the repository's setup command if auth files are stale or missing.
- Do not commit `.env`, generated auth files, reports, traces, screenshots, or videos.

## Spec Pattern

Use this shape for logged-in feature tests, adapting imports and project conventions to the current repository:

```ts
import { test } from '@playwright/test';
import { getEnvironmentBasePath } from 'tests/util';
import { FeaturePage } from 'page-objects/FeaturePage';

test.describe('Feature name tests', () => {
  let basePath: string;
  let featurePage: FeaturePage;

  test.beforeAll(() => {
    basePath = getEnvironmentBasePath();
  });

  test.beforeEach(async ({ page }) => {
    featurePage = new FeaturePage(page);
    await featurePage.navigateToFeaturePage(basePath);
  });

  test('does the user-visible behavior', async () => {
    // Arrange with test data, act through the page object, assert final UI state.
  });
});
```

Use this shape for login-flow tests, adapting helpers and roles to the current repository:

```ts
import { test } from '@playwright/test';
import { getEnvironmentBasePath, getEnvironmentUserDetails, Roles } from 'tests/util';
import { LoginPage } from 'page-objects/LoginPage';

const basePath = getEnvironmentBasePath();
const userDetails = getEnvironmentUserDetails(Roles.Admin);

test('valid login', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.navigateToLogin(basePath);
  await loginPage.login(userDetails.username, userDetails.password);
  await loginPage.verifyLogin();
});
```

## Quality Checklist

- Test is independent and can run in parallel.
- Spec uses a page object for repeated UI actions.
- Assertions verify the result the user cares about, not only that a click occurred.
- User-created data is unique and validated in the UI after creation or update.
- Table/search/detail validation uses stable unique values whenever possible.
- New routes/constants live in the shared util only when reused.
- New random data follows the repository's fixture/helper convention.
- No secrets, auth state JSON, reports, traces, screenshots, or videos are committed.
- No `.only`, unless the user explicitly asked for a temporary debugging change.
- Comments are rare and useful; prefer clear method names.

## Commands

- Use the repository's existing npm scripts or Playwright project names for setup and web execution.
- If this framework's standard scripts are present, refresh setup with `npm run setup:test` or `npm run setup:dev`.
- If script names differ, discover the correct setup/web scripts from `package.json` or the configured Playwright project.
- Run targeted specs with the repository's configured project, for example:

```bash
ENV=test npx playwright test tests/regression/{role}/{feature}.loggedin.spec.ts --project='<web project name>'
```

- Use headed/debug mode only when useful for diagnosing UI behavior:

```bash
ENV=test npx playwright test path/to/file.spec.ts --project='<web project name>' --headed
```

## When Fixing Failures

- Read the failing trace/log first when available.
- Confirm whether setup/auth failed before changing feature tests.
- If a logged-in spec lands on login, refresh setup before changing selectors.
- If a click is intercepted by an overlay/popover/backdrop, close or wait for the blocking UI state in the page object.
- If an assertion is flaky, wait for stable UI state, loader disappearance, URL change, or API-backed data visibility; do not add arbitrary sleeps.
- If app behavior has changed, update the page object and the narrowest affected tests.
- After fixing failures, rerun the targeted web spec until it is green or until a real backend/environment/UI blocker is clearly identified.

## Final Response Checklist

When generating or updating web tests, summarize:

- files created or updated
- flow/page coverage and scenario groups
- page object methods added or changed
- test data strategy
- browser/MCP validation performed or why it could not be performed
- command executed
- final pass/fail result
- UI behavior gaps, selector risks, or backend/environment blockers discovered
