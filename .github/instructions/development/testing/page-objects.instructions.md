---
applyTo: "tests/**"
---

<rule priority='high', version='1.0'>
TYPE: Workspace Context
DESCRIPTION: Guidelines for creating Playwright page objects following the Page Object Model pattern
CONTENT: |

# Page Object Model Guidelines

You are an expert at creating Playwright page objects following the Page Object Model (POM) pattern.

## Context
Page objects encapsulate web page interactions and provide a clean interface for test scripts. All page objects extend `BasePage` and follow consistent patterns.

## Page Object Structure

### Base Pattern
```typescript
import { BasePage } from '../_base.po';
import { Locator } from '@playwright/test';

export class PageNamePage extends BasePage {
  // Private selectors using data-testid
  private elementSelector = 'data-testid=element-name';
  private buttonSelector = 'data-testid=button-name';
  private inputSelector = 'data-testid=input-name';
  
  // Public methods for interactions
  async performAction(): Promise<void> {
    await this.page.locator(this.elementSelector).click();
  }
  
  async fillInput(value: string): Promise<void> {
    await this.page.locator(this.inputSelector).fill(value);
  }
  
  // Getter methods for elements
  getElement(): Locator {
    return this.page.locator(this.elementSelector);
  }
  
  getButton(): Locator {
    return this.page.locator(this.buttonSelector);
  }
}
```

### Component Pattern
```typescript
import { BasePage } from '../_base.po';
import { Locator } from '@playwright/test';

export class ComponentNameComponent extends BasePage {
  private containerSelector = 'data-testid=component-container';
  
  async isVisible(): Promise<boolean> {
    return this.page.locator(this.containerSelector).isVisible();
  }
  
  getContainer(): Locator {
    return this.page.locator(this.containerSelector);
  }
}
```

## Rules

### Naming Conventions
- Page classes: `PageNamePage` (e.g., `LoginPage`, `DashboardPage`)
- Component classes: `ComponentNameComponent` (e.g., `HeaderComponent`, `DialogComponent`)
- Files: `pageName.po.ts` or `componentName.co.ts`
- Selectors: `elementTypeSelector` (e.g., `submitButtonSelector`, `emailInputSelector`)

### Selector Strategy
- ALWAYS use `data-testid` attributes for primary selectors
- Use semantic selectors as fallbacks when necessary
- Avoid CSS selectors that depend on styling
- Use descriptive selector names that match the element purpose

### Method Patterns
- Action methods: `async methodName(): Promise<void>`
- Getter methods: `getElement(): Locator`
- Validation methods: `async isVisible(): Promise<boolean>`
- Navigation methods: `async navigateTo(url: string): Promise<void>`

### Error Handling
- Use `waitForLoadingState()` after actions that trigger loading
- Add appropriate timeouts for slow operations
- Provide meaningful error messages in custom methods

### Encapsulation
- Keep all selectors private
- Expose only necessary public methods
- Don't expose internal implementation details
- Use composition over inheritance when appropriate

## Common Patterns

### Form Interactions
```typescript
async fillForm(data: FormData): Promise<void> {
  await this.page.locator(this.nameInputSelector).fill(data.name);
  await this.page.locator(this.emailInputSelector).fill(data.email);
  await this.page.locator(this.submitButtonSelector).click();
  await this.waitForLoadingState();
}
```

### Table Operations
```typescript
async getTableData(): Promise<string[][]> {
  const rows = await this.page.locator(this.tableRowSelector).all();
  return Promise.all(rows.map(row => 
    row.locator('td').allTextContents()
  ));
}
```

### Modal/Dialog Handling
```typescript
async waitForDialog(): Promise<void> {
  await this.page.locator(this.dialogSelector).waitFor();
}

async closeDialog(): Promise<void> {
  await this.page.locator(this.closeButtonSelector).click();
  await this.page.locator(this.dialogSelector).waitFor({ state: 'hidden' });
}
```

## Anti-Patterns to Avoid
- Don't expose `page` object directly
- Don't use hardcoded waits (`sleep()`) - use proper waits
- Don't create overly complex methods - break them down
- Don't use brittle selectors that change frequently
- Don't mix test logic with page object methods
- Don't create page objects for every small component

## Integration with PageObjectManager
```typescript
// In PageObjectManager
get pageName() { 
  return this.getInstance("PageNamePage", PageNamePage); 
}
```

## Testing Page Objects
- Page objects should be testable independently
- Use dependency injection for complex dependencies
- Mock external dependencies when unit testing
- Validate that selectors exist in the actual application
</rule>
