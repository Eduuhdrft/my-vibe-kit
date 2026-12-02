---
name: playwright-e2e
description: Authors maintainable Playwright E2E test suites, Page Objects, auth fixtures, network mocks and CI configs in TypeScript. Use when writing or stabilizing tests/e2e specs. Don't use for ad-hoc local browser probing scripts (webapp-testing) or unit/integration tests (test-driven-development).
---

# playwright-e2e

## Goal
Deterministic, flake-free E2E specs covering critical user journeys with fast CI execution.

## Use when
- Writing or refactoring Playwright specs (`*.spec.ts`), fixtures or `playwright.config.ts`.
- Fixing flaky selectors, race conditions or auth setup across tests.

## Don't use when
- Ad-hoc one-off local UI inspection/screenshot scripts -> `webapp-testing`.
- Unit/component tests in Vitest/Jest -> `test-driven-development`.

## Triggers
`playwright.config.*`, `*.spec.ts`, `page.getByRole`, `storageState`, "E2E test", "flaky test".

## Checklist
1. Inspect `playwright.config.ts` and existing fixtures before creating new helpers.
2. Test user journeys (auth, checkout, CRUD critical paths), not static copy or internal implementation.
3. Locate elements by user-facing semantics: `getByRole`, `getByLabel`, `getByText`; use `getByTestId` only when semantics aren't unique.
4. Rely on web-first auto-retrying assertions (`await expect(locator).toBeVisible()`); never use `page.waitForTimeout()`.
5. Isolate test state: unique test data per worker/test, reuse authenticated `storageState` via setup project instead of logging in per spec.
6. Mock only external third-party APIs (`page.route`)—keep your own app + test DB real whenever possible.
7. Enable `trace: 'on-first-retry'`, `screenshot: 'only-on-failure'` and `retries: process.env.CI ? 2 : 0`.
8. Run `npx playwright test --repeat-each=3` on new specs to prove zero flakiness.

## Example
```ts
test('creates project and opens workspace', async ({ page }) => {
  await page.goto('/projects');
  await page.getByRole('button', { name: 'New project' }).click();
  await page.getByLabel('Project name').fill(`proj-${Date.now()}`);
  await page.getByRole('button', { name: 'Create' }).click();
  await expect(page).toHaveURL(/\/projects\/[\w-]+/);
});
```

## Anti-patterns
- CSS/XPath chains like `.div > span:nth-child(3)` or arbitrary `waitForTimeout(2000)`.
- Tests that depend on execution order or mutate shared global fixtures.
- Asserting toast disappearance with sleeps instead of waiting on network/DOM state.

## Quality bar
Specs pass 3 consecutive runs locally and in headless mode; zero `waitForTimeout`; semantic locators only.
