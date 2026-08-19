---
name: api-playwright-automation
description: Use this skill when creating, updating, debugging, or reviewing TypeScript Playwright API automation in repositories that use this shared framework pattern, including authenticated API contexts, API specs, payload factories, response validation helpers, negative tests, token setup, and API project execution commands.
---

# Playwright API Automation

## Purpose

Build reliable API automation that follows the current repository's Playwright TypeScript framework. Prefer existing helpers for auth, environment routing, payload factories, shared validation, logging, and per-test data creation.

## First Read

Use this skill file as the primary source of truth for API framework conventions during normal testcase generation. Do not perform a full framework review for every request.

For normal API testcase generation, do only lightweight verification when needed:

- Read the closest existing `api/{module}Factory.ts` and `tests/api/{module}Api.spec.ts` pattern if a similar module exists.
- Read `tests/util/common.ts` only when adding or reusing validators.
- Read `tests/util/apiClient.ts` only when request-context behavior, headers, or auth role selection is unclear.
- Read `playwright.config.ts` only when the API project name, command, setup dependency, or execution behavior is unclear.

Perform a full framework review only in these cases:

- During the bi-weekly skill refresh.
- Immediately after the user says the API framework changed.
- When tests fail due to framework mismatch, changed helper signatures, changed auth/session behavior, or changed Playwright project configuration.
- When no similar factory/spec pattern exists and the correct local convention cannot be inferred.

For a full framework review, inspect:

- `playwright.config.ts` for the configured API project, setup dependency, token storage state, and reporter settings.
- `tests/global.setup.ts` for how API tokens are fetched and saved.
- `tests/util/apiClient.ts` for authenticated request context creation.
- `tests/util/token.ts` for token loading and error behavior.
- `tests/util/index.ts` for API base URLs, environments, and roles.
- `tests/util/common.ts` for response validators and random data helpers.
- Existing factories under `api/`, especially the closest `{module}Factory.ts`.
- Existing specs under `tests/api/`.

## Framework Refresh Policy

- Refresh this skill against the real framework every two weeks by doing a full framework review and updating this file if paths, commands, helpers, validators, auth setup, project names, or conventions changed.
- If the framework changes before the bi-weekly refresh, update this skill immediately.
- Whenever this skill is updated, add a short entry to `Skill Improvements Log` in this file.
- During normal testcase generation, avoid rereading the full framework unless one of the full-review conditions in `First Read` applies.

## Framework Conventions

- Framework: `@playwright/test` APIRequestContext with TypeScript.
- API base URL should come from the repository's existing environment/base-url helper.
- Environment selection should follow the repository's existing convention, such as `ENV=<env>` or npm scripts.
- API auth should use the repository's existing setup project, token/session files, and token helper.
- Default `createApiContext()` or the equivalent local helper should use the repository's default authenticated API role.
- Add role-specific API context helpers only when a test actually needs a non-default role token.
- API spec files follow `{module}Api.spec.ts`.
- Payload factories live in `api/` and include `Factory` in the filename.

## Where To Put Code

- New API specs: `tests/api/{module}Api.spec.ts`.
- New payload factories and negative-test matrices: `api/{module}Factory.ts`.
- Shared API response validators: `tests/util/common.ts`.
- Authenticated request context changes: `tests/util/apiClient.ts`.
- Token reading/writing behavior: `tests/util/token.ts`.
- Environment and role config: `tests/util/index.ts`.

## API Client Rules

- Use `createApiContext()` or the repository's equivalent API context helper instead of creating request contexts directly inside specs when the default authenticated role is enough.
- Keep headers centralized in `tests/util/apiClient.ts`: Authorization, `Content-Type`, and `Accept`.
- Use relative paths in specs, for example `apiContext.get('/user/{id}')`, because the base URL is already configured.
- Dispose request contexts if a new spec creates many contexts or creates role-specific contexts manually.
- Do not hardcode tokens or credentials in specs. Credentials belong in `.env` or CI secrets.

## Factory Rules

- Factories should return complete, valid payloads by default.
- Use the repository's existing random data helpers, such as `testData`, `RandomDataGenerator`, or faker utilities, for realistic and unique values.
- When a user asks for dynamic/random API data, prefer `@faker-js/faker` in a focused util under `tests/util/` and keep metadata/enums stable.
- Do not put large module-specific API payload data into `tests/data/testData.ts` unless the repository already stores that module's API data there.
- Keep UI display role names and API role keys separate. API role keys should come from the repository's existing role/test-data convention.
- Use typed payload exports, for example `CreateEmployeePayload` and `UpdateEmployeePayload`.
- Put negative-test case arrays near the factory that owns the payload shape.
- Negative test cases should declare:
  - a clear `name`
  - a `modify(payload)` function
  - expected status
  - expected field/message details
- Avoid shared mutable payloads between tests; each test should call the factory again.

## Coverage Planning Rules

When the user asks to generate API tests from API documentation, first build an endpoint-wise coverage matrix from the provided docs before coding. Prefer broad regression coverage when the prompt says "cover all scenarios", "do not miss scenarios", "e2e API", or similar.

For every documented endpoint, consider separate tests for:

- positive happy path
- response wrapper validation
- required fields and non-empty IDs
- request payload to response business-field matching
- field type validation
- timestamp/date validation
- default status, flags, source, role, or ownership values
- duplicate/conflict behavior when unique fields exist
- field-level required validations
- invalid format validations for email, phone, date, IDs, and numbers when supported
- invalid enum/metadata values
- invalid path/body ID scenarios
- list/search no-result behavior
- list/search/filter/pagination behavior when supported
- multiple-record creation when the API allows repeated child records

Do not stop at a single chained flow. Add focused endpoint-level tests plus one full e2e flow that chains the documented business journey.

If the docs list payloads and responses, validate both contract shape and business behavior. If docs are incomplete, infer from existing tests and live responses, then keep assertions conservative.

## Spec Pattern

Use this shape for endpoint specs:

```ts
import { test, expect } from '@playwright/test';
import { createApiContext } from 'tests/util/apiClient';
import { log } from 'tests/util/logger';
import {
  validateResponseWrapper,
  validateFieldsExist,
  validateFieldsNotEmpty,
} from 'tests/util/common';
import { getCreateModulePayload } from 'api/moduleFactory';

const MODULE_BASE = '/module';
const RESPONSE_WRAPPER_FIELDS = ['data', 'success'];

test.describe('Module API Tests:', () => {
  let apiContext: Awaited<ReturnType<typeof createApiContext>>;

  test.beforeAll(async () => {
    apiContext = await createApiContext();
  });

  test.afterAll(async () => {
    await apiContext.dispose();
  });

  test('creates a module record', async () => {
    const payload = getCreateModulePayload();
    const response = await apiContext.post(MODULE_BASE, { data: payload });
    const body = await response.json();

    if (!response.ok()) {
      log.error(`Request failed with status ${response.status()}`);
      log.error(`Response body: ${JSON.stringify(body, null, 2)}`);
    }

    expect(response.status()).toBe(200);
    validateResponseWrapper(body, RESPONSE_WRAPPER_FIELDS);
    validateFieldsExist(body.data, ['_id']);
    validateFieldsNotEmpty(body.data, ['_id']);
  });
});
```

## Validation Rules

- Always assert the HTTP status.
- Parse JSON once per response and reuse the body.
- Validate the response wrapper with `validateResponseWrapper` when the endpoint follows `{ data, success, message? }`.
- Validate required fields with `validateFieldsExist`.
- Validate non-empty IDs and key business fields with `validateFieldsNotEmpty`.
- Validate primitive types with `validateFieldTypes`.
- Validate ISO timestamps with `validateDateFormat`.
- For create/update tests, compare important returned fields to the payload.
- For get tests, create the entity first, then fetch by returned ID; do not depend on existing environment data.
- For negative tests, assert both status and the field-specific error message when the API returns one.
- For list tests, create or locate test-owned data first when possible, then validate search/filter results by stable IDs rather than only by names.
- If response fields are server-generated or normalized, assert presence/type/value rules instead of blindly comparing to the request payload.

## Test Independence

- Each test should create the data it needs.
- Do not depend on execution order.
- Do not depend on pre-existing records unless the user explicitly asks for a smoke test against seeded data.
- Keep created data unique to avoid collisions during parallel execution.
- If cleanup endpoints exist and are stable, add cleanup in `test.afterEach`; otherwise prefer unique disposable data.

## Logging

- Use `log` from `tests/util/logger` for useful debugging context.
- Log IDs, emails, and statuses that help diagnose failures.
- Avoid logging access tokens, passwords, or full auth files.
- Failure logs should include response status and pretty-printed response body.

## Commands

- Use the repository's existing npm scripts or Playwright project names for setup and API execution.
- If this framework's standard scripts are present, refresh tokens with `npm run setup:test` or `npm run setup:dev`.
- If this framework's standard scripts are present, run API tests with `npm run test:api` or `npm run dev:api`.
- If script names differ, discover the correct setup/API scripts from `package.json` or the configured Playwright project.
- Run a single API file with the repository's configured API project, for example:

```bash
ENV=test npx playwright test tests/api/{module}Api.spec.ts --project='<api project name>'
```

- List tests with the repository's existing list command, such as `npm run test:list` if present.
- Open reports with the repository's existing report command, such as `npm run report` if present.

## Quality Checklist

- Spec uses `createApiContext()` or a justified role-specific variant.
- Payloads come from a factory and generate unique test data.
- Tests assert status, wrapper shape, business fields, and important types.
- Negative cases cover validation errors and expected error payloads.
- No secrets, tokens, auth JSON, reports, traces, screenshots, or videos are committed.
- No `.only`, unless the user explicitly asked for a temporary debugging change.
- Any reusable endpoint helper is local to the spec until at least two specs need it.

## When Fixing Failures

- If token file is missing or empty, run setup before changing API code.
- If the API returns an unexpected status, log and inspect the full body first.
- If a negative test reveals an API bug, keep the skip/comment narrow and explicit, as in the existing password mismatch case.
- If the backend accepts an invalid or empty field that the docs imply should fail, do not keep a flaky failing test. Replace it with a validation scenario the API actually enforces and summarize the backend validation gap.
- If response shape changed, update shared validators only when the change applies across endpoints; otherwise update the specific spec.
- If data conflicts cause failures, improve the factory's uniqueness instead of serializing the test suite.
- After fixing failures, rerun the targeted API spec until it is green or until a real backend/environment blocker is clearly identified.

## Final Response Checklist

When generating or updating API tests, summarize:

- files created or updated
- endpoint coverage and scenario groups
- dynamic data/factory strategy
- command executed
- final pass/fail result
- backend validation gaps or behavior discoveries
