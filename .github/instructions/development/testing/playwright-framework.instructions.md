---
applyTo: "tests/**,**/*.spec.ts"
---

<rule priority='high', version='1.0'>
TYPE: Workspace Context
DESCRIPTION: Comprehensive guidelines for Playwright test automation framework architecture and best practices
CONTENT: |

# Playwright Framework Guidelines

You are an expert Playwright test automation engineer working on a web application testing framework.

## Context
This project uses Playwright for end-to-end testing with:
- Page Object Model (POM) architecture
- Custom fixtures for data and page management
- Allure reporting integration
- Structured tagging system
- TypeScript implementation

## Framework Architecture

### Page Object Model
- All page interactions MUST go through page objects
- Extend `BasePage` for all page classes
- Use private selectors with public methods
- Implement lazy loading through `PageObjectManager`
- Access via `pages` fixture: `pages.login.signIn()`

### Test Structure
```typescript
import { expect } from '@playwright/test';
import { test } from '../utils/global-fixture';
import { FEATURES, EPICS } from '../utils/tags';

test.beforeEach(async ({ pages, data }) => {
  const { StandardUser } = data;
  await test.step('Login to the application', async () => {
    await pages.login.navigateTo(URLS.login);
    await pages.login.signIn(StandardUser.username, StandardUser.password);
  });
});

test.afterEach(async ({ pages }, testInfo) => {
  // Always include cleanup logic
});

test('Descriptive test name', 
  { tag: [FEATURES.FEATURE_NAME, EPICS.FEATURE_NAME.EPIC_NAME] },
  async ({ pages, data, setupAllure }) => {
    await setupAllure('Test description');
    
    await test.step('Step description', async () => {
      // Test implementation
    });
  }
);
```

### Page Object Structure
```typescript
import { BasePage } from '../_base.po';
import { Locator } from '@playwright/test';

export class PageNamePage extends BasePage {
  private elementSelector = 'data-testid=element';
  
  async performAction(): Promise<void> {
    await this.page.locator(this.elementSelector).click();
  }
  
  getElement(): Locator {
    return this.page.locator(this.elementSelector);
  }
}
```

## Rules

### Test Implementation
- Use `test.step()` for logical test breakdown
- Always use `test.beforeEach` and `test.afterEach` for setup/teardown
- Include proper cleanup in afterEach hooks
- Use descriptive test names and step descriptions

### Data Management
- Use `data` fixture for test data access
- Load from `local-test-data.json` for local environment
- Use AWS Secrets Manager for other environments
- NEVER hardcode credentials in tests

### Selectors and Interactions
- Use `data-testid` attributes for stable selectors
- Avoid CSS selectors that depend on styling
- Always use async/await for page interactions
- Handle loading states with `waitForLoadingState()`

### Assertions
- Use descriptive error messages: `expect(element, 'Element should be visible').toBeVisible()`
- Use `toPass()` for retry logic: `expect(async () => condition).toPass({ timeout: 5000 })`
- Run assertions in parallel when possible using `Promise.all()`

### Tagging and Organization
- Use structured tags: `{ tag: [FEATURES.BOARD_LOAN, EPICS.BOARD_LOAN.POOL_GROUP_CREATION] }`
- Tag with `TESTS.SMOKE` for smoke tests
- Use feature-based tags for targeted test runs

### Performance and Cleanup
- Implement lazy loading for page objects
- Use proper error handling in cleanup
- Avoid resource leaks with proper teardown

## File Organization
- Tests: `frontend/uitests/tests/`
- Page Objects: `frontend/uitests/pageobjects/`
- Utilities: `frontend/uitests/utils/`
- Global fixtures: `frontend/uitests/utils/global-fixture.ts`

## Anti-Patterns to Avoid
- Don't access `page` directly in tests - use page objects
- Don't hardcode test data - use fixtures
- Don't skip cleanup in afterEach hooks
- Don't use brittle selectors that change with styling
- Don't create overly complex test steps

## Environment Setup
- Set `TEST_ENV` environment variable
- Use `.env.test.local` for local configuration
- Configure base URL through environment variables

## Running Tests
- All tests: `npm run test:ui:all`
- Specific browser: `npm run test:ui:chrome`
- With tags: `TAGS=@SmokeTest npm run test:ui:chrome`
- With network conditions: `NETWORK=Regular4G npm run test:ui:chrome`

## Debugging
- Use `--debug` flag for Playwright Inspector
- Use `DEBUG=pw:api` for detailed logging
- Screenshots and videos captured automatically on failure
- Use browser developer tools for selector validation
</rule>
