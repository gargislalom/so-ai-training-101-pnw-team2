---
applyTo: "tests/**,**/*.test.ts"
---

<rule priority='high', version='1.0'>
TYPE: Workspace Context
DESCRIPTION: Guidelines for creating reusable Playwright test utilities and helper functions
CONTENT: |

# Test Utilities Guidelines

You are an expert at creating Playwright test utilities and helper functions.

## Context
Test utilities provide reusable functionality across the test suite including data generation, table operations, network handling, and custom fixtures.

## Utility Categories

### Data Utilities
Create utilities for generating and managing test data:

```typescript
// data/entityName.data.ts
export async function generateEntityData(count: number): Promise<EntityData[]> {
  // Generate test data logic
}

export async function cleanupCreatedEntities(
  entityIds: string[],
  pages: PageObjectManager,
  testFile: string
): Promise<void> {
  // Cleanup logic with proper error handling
}

export async function verifyEntityDataInTable(
  table: TableUtils,
  expectedData: EntityData[],
  staticConfig: StaticConfig | null,
  scope: string
): Promise<void> {
  // Verification logic
}
```

### Table Utilities
Provide consistent table interaction methods:

```typescript
// table.ts
export class TableUtils {
  constructor(private page: Page, private tableSelector: string) {}
  
  async getRowCount(): Promise<number> {
    return this.page.locator(`${this.tableSelector} tbody tr`).count();
  }
  
  async getCellText(rowIndex: number, colIndex: number): Promise<string> {
    return this.page
      .locator(`${this.tableSelector} tbody tr`)
      .nth(rowIndex)
      .locator('td')
      .nth(colIndex)
      .textContent() || '';
  }
  
  async clickCell(rowIndex: number, colIndex: number): Promise<void> {
    await this.page
      .locator(`${this.tableSelector} tbody tr`)
      .nth(rowIndex)
      .locator('td')
      .nth(colIndex)
      .click();
  }
}
```

### Network Utilities
Handle network conditions and API interactions:

```typescript
// network.ts
export const NetworkPresets = {
  Regular4G: { downloadThroughput: 4000000, uploadThroughput: 3000000 },
  Slow3G: { downloadThroughput: 500000, uploadThroughput: 500000 }
} as const;

export async function setNetworkConditions(
  page: Page,
  preset: keyof typeof NetworkPresets
): Promise<void> {
  // Network configuration logic
}
```

### Date Utilities
Provide date formatting and manipulation:

```typescript
// dates.ts
export function formatDateForForm(date: Date): string {
  return date.toISOString().split('T')[0];
}

export function addDays(date: Date, days: number): Date {
  const result = new Date(date);
  result.setDate(result.getDate() + days);
  return result;
}
```

## Global Fixtures

### Custom Fixtures Pattern
```typescript
// global-fixture.ts
import { test as baseTest } from '@playwright/test';
import { PageObjectManager } from './pageObjectManager';

type TestFixtures = {
  pages: PageObjectManager;
  data: TestData;
  setupAllure: (config: AllureConfig) => Promise<void>;
};

export const test = baseTest.extend<TestFixtures>({
  pages: async ({ page }, use) => {
    const pageManager = new PageObjectManager(page);
    await use(pageManager);
  },
  
  data: async ({}, use) => {
    const testData = await loadTestData();
    await use(testData);
  },
  
  setupAllure: async ({}, use) => {
    await use(async (config: AllureConfig) => {
      // Allure setup logic
    });
  }
});
```

## Rules

### Utility Design Principles
- Create single-responsibility utilities
- Use dependency injection for page objects
- Provide clear error messages
- Include proper TypeScript typing
- Handle edge cases gracefully

### Error Handling
- Always include try-catch blocks for cleanup utilities
- Log errors with context information
- Provide meaningful error messages
- Don't swallow exceptions silently

### Async Patterns
- Use async/await consistently
- Handle Promise rejections properly
- Avoid callback hell
- Use Promise.all() for parallel operations

### Type Safety
- Define interfaces for complex data structures
- Use generics for reusable utilities
- Provide proper return types
- Use strict TypeScript configuration

## Common Utility Patterns

### API Utilities
```typescript
export class ApiUtils {
  constructor(private baseUrl: string) {}
  
  async makeRequest<T>(
    endpoint: string,
    options: RequestOptions = {}
  ): Promise<T> {
    // API request logic with error handling
  }
}
```

### File Utilities
```typescript
export async function uploadFile(
  page: Page,
  fileSelector: string,
  filePath: string
): Promise<void> {
  const [fileChooser] = await Promise.all([
    page.waitForEvent('filechooser'),
    page.locator(fileSelector).click()
  ]);
  await fileChooser.setFiles(filePath);
}
```

### Wait Utilities
```typescript
export async function waitForCondition(
  condition: () => Promise<boolean>,
  timeout: number = 5000,
  interval: number = 100
): Promise<void> {
  const startTime = Date.now();
  
  while (Date.now() - startTime < timeout) {
    if (await condition()) return;
    await new Promise(resolve => setTimeout(resolve, interval));
  }
  
  throw new Error(`Condition not met within ${timeout}ms`);
}
```

## Configuration Utilities

### Environment Configuration
```typescript
// config.ts
export const getConfig = () => ({
  baseUrl: process.env.BASE_URL || 'http://localhost:3000',
  testEnv: process.env.TEST_ENV || 'local',
  timeout: parseInt(process.env.TIMEOUT || '30000')
});
```

### Constants Management
```typescript
// constants.ts
export const URLS = {
  login: '/login',
  dashboard: '/dashboard',
  poolGroupDetails: (id: string) => `/pool-groups/${id}`
} as const;
```

## Performance Utilities

### Measurement Utilities
```typescript
export class PerformanceUtils {
  async measurePageLoad(page: Page, url: string): Promise<PerformanceMetrics> {
    // Performance measurement logic
  }
  
  async validatePerformanceMetrics(
    metrics: PerformanceMetrics,
    thresholds: PerformanceThresholds
  ): Promise<void> {
    // Validation logic
  }
}
```

## Anti-Patterns to Avoid
- Don't create utilities that are too generic
- Don't mix concerns in single utility files
- Don't create utilities for one-time use
- Don't ignore error handling in utilities
- Don't create utilities that depend on specific page objects
- Don't use utilities to bypass page object patterns

## Testing Utilities
- Write unit tests for complex utilities
- Mock external dependencies
- Test error conditions
- Validate input parameters
- Ensure utilities are framework-agnostic where possible
</rule>
