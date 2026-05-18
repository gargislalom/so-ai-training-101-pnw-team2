---
applyTo: "**/*.test.ts,**/*.spec.ts"
---

# Unit Testing Guide

## Philosophy

Focus on **high-value tests**: integration points and business-critical logic.

**Prioritize**: Component tests > Unit tests • Integration points > Implementation • Business logic > Trivial code
**Skip**: Getters/setters • DTOs • Config readers • Simple pass-through methods

## Test File Organization

**Co-locate tests with source files**:

```
src/services/
├── loan.service.ts
├── loan.service.spec.ts      ← Test next to implementation
```

**DO NOT** create `test/unit/` directories. Use `*.spec.ts` or `*.test.ts` naming.

## Risk-Based Coverage

| Risk          | Coverage       | When                                                               |
| ------------- | -------------- | ------------------------------------------------------------------ |
| 🔴 **HIGH**   | >90%           | Financial, auth, compliance, data integrity, external integrations |
| 🟡 **MEDIUM** | Critical paths | Business rules, orchestration, complex transformations             |
| 🟢 **LOW**    | Minimal/None   | Simple CRUD, DTOs, configs, pass-through methods                   |

## Decision Framework

```
1. HIGH RISK (financial, auth, compliance)?
   → YES: Comprehensive tests (>90% coverage)
   → NO: Continue

2. INTEGRATION POINT (orchestration, external dependencies)?
   → YES: Component tests
   → NO: Continue

3. BUSINESS-CRITICAL LOGIC?
   → YES: Focused tests for main scenarios
   → NO: Continue

4. SIMPLE/TRIVIAL CODE (DTOs, configs, getters)?
   → YES: Skip
   → NO: Minimal tests
```

## Component Test Priority

Focus on **integration points**:

**Internal**: Parent/child classes, composition, service orchestration, dependency chains
**External**: Service boundaries, APIs, databases, message queues, file systems, third-party libs
**Cross-cutting**: Auth/authz, error handling, validation, logging, config

## What to Test vs Skip

### ✅ Test

```typescript
// Orchestration (MEDIUM-HIGH risk)
class PortfolioManager {
  async rebalance(portfolio: Portfolio): Promise<Result> {
    const risk = await this.riskAnalyzer.analyze(portfolio);
    const allocations = await this.optimizer.optimize(portfolio, risk);
    return this.tradingEngine.execute(portfolio, allocations);
  }
}

// High-risk business logic
class AuthService {
  async validateToken(token: string): Promise<UserContext> { /* ... */ }
}

// External integration
class PaymentGateway {
  async processPayment(payment: Payment): Promise<Result> { /* ... */ }
}
```

### ❌ Skip

```typescript
// Simple DTO
class UserDto {
  getName(): string { return this.name; }
}

// Config reader
class Config {
  getApiUrl(): string { return process.env.API_URL; }
}

// Pass-through
class Repository {
  async save(entity: Entity): Promise<void> {
    await this.db.put(entity); // No logic
  }
}
```

## Vitest Framework

### Setup

```typescript
import { describe, it, expect, beforeEach, vi } from 'vitest';

describe('ServiceName', () => {
  let service: ServiceType;
  const mockDep = { method: vi.fn() } as unknown as DepType;

  beforeEach(() => {
    vi.clearAllMocks();
    service = new ServiceType(mockDep);
  });

  it('should process successfully', async () => {
    // Arrange
    mockDep.method.mockResolvedValue({ result: 'success' });

    // Act
    const result = await service.process();

    // Assert
    expect(result).toEqual({ result: 'success' });
    expect(mockDep.method).toHaveBeenCalledWith(expectedArgs);
  });
});
```

**CRITICAL**: Use `vi` not `jest`:

- ✅ `vi.fn()`, `vi.clearAllMocks()`, `vi.mock()`, `vi.hoisted()`
- ❌ `jest.fn()`, `jest.clearAllMocks()`, `jest.mock()`

### Test Structure: Arrange-Act-Assert

```typescript
it('should calculate payment correctly', async () => {
  // Arrange - Setup
  const loan = { principal: 100000, rate: 3.5, term: 360 };

  // Act - Execute
  const payment = calculator.getMonthlyPayment(loan);

  // Assert - Verify
  expect(payment).toBeCloseTo(449.04, 2);
});
```

## Mocking Patterns

### Services/Repositories

```typescript
const mockRepo = {
  getById: vi.fn(),
  save: vi.fn(),
} as unknown as RepoType;

// Mock returns
mockRepo.getById.mockResolvedValue({ id: '123' });
mockRepo.save.mockRejectedValue(new Error('Failed'));

// Verify
expect(mockRepo.getById).toHaveBeenCalledWith('123');
```

### AWS SDK

```typescript
const mockDynamoDocClient = {
  send: vi.fn(),
} as unknown as DynamoDBDocumentClient;

const mockS3Client = {
  send: vi.fn(),
} as unknown as S3Client;

mockDynamoDocClient.send.mockResolvedValue({
  Item: { pk: 'USER#123', name: 'Test' },
});
```

### Module-Level Initialization (CRITICAL)

**Use `vi.hoisted()` for mocks referenced in `vi.mock()`**:

```typescript
// Step 1: Define mocks with vi.hoisted() FIRST
const mockService = vi.hoisted(() => ({
  process: vi.fn(),
}));

// Step 2: Mock modules BEFORE importing
vi.mock('../service', () => ({
  MyService: vi.fn(() => mockService),
}));

// For IoC containers
vi.mock('../ioc/container', () => ({
  container: {
    resolve: vi.fn((token) => {
      if (token === 'Service') return mockService;
      return null;
    }),
  },
}));

// Step 3: Import AFTER mocks
import { handler } from './handler';

// Step 4: Configure in tests
describe('Handler', () => {
  beforeEach(() => {
    vi.clearAllMocks();
    mockService.process.mockResolvedValue('result');
  });
  // Tests...
});
```

**Why**: Modules with top-level initialization need mocks available during import.

### Repository Base Methods

```typescript
beforeEach(() => {
  repository = new LoanRepository(mockLogger, mockConfig, mockClient);

  // Mock base class methods
  (repository as any).get = vi.fn();
  (repository as any).put = vi.fn();
  (repository as any).query = vi.fn();
});
```

## Test Examples

### Service Test

```typescript
describe('LoanService', () => {
  let service: LoanService;
  const mockRepo = { getById: vi.fn(), save: vi.fn() } as unknown as LoanRepo;

  beforeEach(() => {
    vi.clearAllMocks();
    service = new LoanService(mockRepo);
  });

  describe('getLoan', () => {
    it('should return loan by ID', async () => {
      const loan = { id: 'loan-123', amount: 100000 };
      mockRepo.getById.mockResolvedValue(loan);

      const result = await service.getLoan('loan-123');

      expect(result).toEqual(loan);
      expect(mockRepo.getById).toHaveBeenCalledWith('loan-123');
    });

    it('should throw when not found', async () => {
      mockRepo.getById.mockResolvedValue(null);

      await expect(service.getLoan('loan-123')).rejects.toThrow('Loan not found');
    });

    it('should handle repository errors', async () => {
      mockRepo.getById.mockRejectedValue(new Error('DB error'));

      await expect(service.getLoan('loan-123')).rejects.toThrow('DB error');
    });
  });
});
```

### Repository Test

```typescript
describe('LoanRepository', () => {
  let repository: LoanRepository;

  beforeEach(() => {
    repository = new LoanRepository(mockLogger, mockConfig, mockClient);
    (repository as any).get = vi.fn();
    (repository as any).put = vi.fn();
  });

  it('should get loan with correct keys', async () => {
    const loan = { pk: 'LOAN#123', sk: 'META', amount: 100000 };
    (repository as any).get.mockResolvedValue(loan);

    const result = await repository.getLoan('123');

    expect(result).toEqual(loan);
    expect((repository as any).get).toHaveBeenCalledWith('LOAN#123', 'META');
  });

  it('should save loan with correct structure', async () => {
    const loan = { id: '123', amount: 100000 };

    await repository.saveLoan(loan);

    expect((repository as any).put).toHaveBeenCalledWith(
      expect.objectContaining({ pk: 'LOAN#123', amount: 100000 })
    );
  });
});
```

### Lambda Handler Test

```typescript
describe('ProcessLoanHandler', () => {
  let handler: ProcessLoanHandler;
  const mockService = { processLoan: vi.fn() } as unknown as LoanService;

  beforeEach(() => {
    vi.clearAllMocks();
    handler = new ProcessLoanHandler(mockService);
  });

  it('should return success response', async () => {
    const event = { loanId: '123', action: 'approve' };
    mockService.processLoan.mockResolvedValue({ id: '123', status: 'APPROVED' });

    const result = await handler.handle(event);

    expect(result.statusCode).toBe(200);
    expect(JSON.parse(result.body)).toEqual({ id: '123', status: 'APPROVED' });
  });

  it('should return error response on failure', async () => {
    const event = { loanId: '123', action: 'approve' };
    mockService.processLoan.mockRejectedValue(new Error('Failed'));

    const result = await handler.handle(event);

    expect(result.statusCode).toBe(500);
  });
});
```

### Validation Test

```typescript
describe('LoanRequestSchema', () => {
  it('should validate valid request', () => {
    const valid = { amount: 100000, term: 360, rate: 3.5, borrower: 'John' };
    expect(LoanRequestSchema.validateSync(valid)).toEqual(valid);
  });

  it('should reject invalid amount', () => {
    const invalid = { amount: -100, term: 360, rate: 3.5, borrower: 'John' };
    expect(() => LoanRequestSchema.validateSync(invalid)).toThrow(/amount must be greater than 0/);
  });

  it('should require borrower name', () => {
    const invalid = { amount: 100000, term: 360, rate: 3.5 };
    expect(() => LoanRequestSchema.validateSync(invalid)).toThrow(/borrower is a required field/);
  });
});
```

## File Processing Tests (Excel/CSV)

When testing file processing:

```typescript
describe('FileProcessor', () => {
  it('should map file data to model objects', async () => {
    const fileData = [{ col1: 'value1', col2: 'value2' }];
    mockFileReader.read.mockResolvedValue(fileData);

    const result = await processor.process('file.xlsx');

    expect(result).toEqual([{ field1: 'value1', field2: 'value2' }]);
  });

  it('should handle malformed files', async () => {
    mockFileReader.read.mockRejectedValue(new Error('Invalid format'));

    await expect(processor.process('bad.xlsx')).rejects.toThrow('Invalid format');
  });
});
```

**Focus**: Data mapping correctness, malformed file handling, edge cases in data transformation.

## Error Handling

Always test error scenarios:

```typescript
describe('Error handling', () => {
  it('should throw custom error for invalid state', async () => {
    mockRepo.getById.mockResolvedValue({ id: '123', status: 'CLOSED' });

    await expect(service.approve('123')).rejects.toThrow('Cannot approve closed loan');
  });

  it('should propagate repository errors', async () => {
    mockRepo.getById.mockRejectedValue(new Error('Connection failed'));

    await expect(service.getLoan('123')).rejects.toThrow('Connection failed');
  });
});
```

## Test Naming

```typescript
// ✅ GOOD - Descriptive, explains behavior
it('should return loan when ID exists');
it('should throw NotFoundError when loan does not exist');
it('should calculate monthly payment for 30-year term');

// ❌ BAD - Vague
it('gets loan');
it('test error');
it('works');
```

## Running Tests

```bash
npm run test:unit                    # Run all
npm run test:unit:coverage           # With coverage
npm run test:unit -- path/to/file.spec.ts  # Specific file
npm run test:unit -- --watch         # Watch mode
```

## Checklist

- [ ] Co-locate test with source (`*.spec.ts`)
- [ ] Import from `vitest` (not `jest`)
- [ ] Use `vi.fn()` for mocks
- [ ] Clean up with `vi.clearAllMocks()` in `beforeEach()`
- [ ] Use `vi.hoisted()` for module-level mocks
- [ ] Mock external dependencies (AWS SDK, repos, APIs)
- [ ] Test success and error paths
- [ ] Use descriptive test names
- [ ] Verify calls with `toHaveBeenCalledWith()`
- [ ] High-risk: >90% coverage
- [ ] Skip trivial code (DTOs, getters)

## Key Principles

✅ Integration points first (highest value)
✅ Risk-based coverage (90% high, selective medium, skip low)
✅ Mock external dependencies, real business logic
✅ Arrange-Act-Assert structure
✅ Descriptive names
✅ Test success + error paths
✅ Use `vi.hoisted()` for module-level mocks
✅ Co-locate tests with source
