---
applyTo: "**/*.test.ts,**/*.spec.ts"
---

# API Testing Guide

## Core Philosophy

Write **valuable** tests that verify **business workflows** and **data integrity**.

**Focus on**: Integration over isolation • Behavior over implementation • Workflows over endpoints
**Skip**: Schema validation • Standard CRUD • Framework behaviors • Low-risk checks

## Decision Framework

### Risk Assessment

| Risk          | Criteria                                                       | Action                            |
| ------------- | -------------------------------------------------------------- | --------------------------------- |
| 🔴 **HIGH**   | Financial data, compliance, state transitions, bulk operations | MUST test thoroughly (8-12 tests) |
| 🟡 **MEDIUM** | Complex queries, business logic, relationships                 | Test selectively (3-7 tests)      |
| 🟢 **LOW**    | Schema validation, standard CRUD, simple reads                 | Skip or minimal (0-2 tests)       |

### Workflow Context

```
Is this endpoint part of a user workflow?
├─ YES: Part of EXISTING workflow → Update existing workflow test
├─ YES: FIRST endpoint in new workflow → Create new workflow test with TODOs
├─ YES: NEXT step in partial workflow → Update workflow test, fill in next step
├─ NO: Complex standalone (high risk) → Create endpoint-specific test
└─ NO: Simple utility (low risk) → Defer until used in workflow
```

## Test Organization (3 Tiers)

Organize tests in your test directory under:

**TIER 1: `workflows/`** - Multi-step user journeys (highest value)
- File: `[workflow-name]-workflow.spec.ts`
- Example: `loan-approval-workflow.spec.ts`

**TIER 2: `endpoints/`** - Complex business rules, high-risk operations
- File: `[domain]-[operation].spec.ts`
- Example: `loan-bulk-update.spec.ts`, `investor-balance-calculation.spec.ts`
- Count: 3-12 tests typically

**TIER 3: `edge-cases/`** - Complex validation, auth samples, edge conditions
- File: `[category].spec.ts`
- Example: `validation.spec.ts`, `authorization.spec.ts`
- Count: 1-3 tests per category

## What to Test vs Skip

### ✅ TEST - Business Logic

- Custom business validation (cross-field logic, state dependencies)
- Data integrity across service boundaries
- Aggregation/computation correctness
- State transitions and workflows
- Auth samples (2-3 representative endpoints)
- Complex date/time business rules
- Numeric boundaries with business meaning

### ❌ SKIP - Framework & Schema

**Framework (trust it):**
- URL encoding, parameter parsing, HTTP behaviors, JSON serialization
- Type checking, required fields, format validation (email, UUID)
- Enum values, min/max length (unless business constraint)
- Timeouts, rate limiting (unless business rule)

**Redundant:**
- Same validation multiple times
- Every invalid value (1 representative test sufficient)
- Multiple character sets (1 test sufficient)

## Test Count Guidelines

| Endpoint Type      | Test Count | Red Flag                     |
| ------------------ | ---------- | ---------------------------- |
| Simple GET (by ID) | 0-1        | >2 likely testing framework  |
| Simple CRUD        | 0-2        | >3 likely testing schema     |
| Medium complexity  | 3-7        | >10 check for redundancy     |
| High complexity    | 8-12       | >15 likely testing framework |

**Before adding test:** Would this catch a real bug? Business or framework? Already covered? Cost if breaks?

## Required Imports

```typescript
import { test, describe, expect, HttpStatus, DynamoUtil } from '<PACKAGE_NAMESPACE>/test-foundation';
import { generators } from '<PACKAGE_NAMESPACE>/test-data-generator';
import DomainApi from '../../utils/api/[domain].api';
import { createResource, deleteResource } from '../../utils/hooks/[domain].hooks';

const api = new DomainApi();
const dynamoUtil = new DynamoUtil(); // Optional: for direct DB ops
const tableName = globalThis.testConfig.loansDynamoDbTableName;
```

## Implementation Patterns

### Pattern 1: Workflow Test

```typescript
/**
 * WORKFLOW NAME
 * Status: ✅ COMPLETE (or ⚠️ IN PROGRESS)
 * Steps: 1. ✅ Step name 2. 📋 TODO: Next step - TICKET-XXX
 */
describe('Loan Approval Workflow', () => {
  let loanId: string;

  beforeAll(async () => { loanId = await createLoan(); });
  afterAll(async () => { await deleteLoan(loanId); });

  test('should complete approval workflow', async () => {
    // Step 1: Submit
    const submit = await api.submitLoan(loanId);
    expect(submit?.status).toBe(HttpStatus.Created);

    // Step 2: Review
    const review = await api.reviewLoan(loanId, { approved: true });
    expect(review?.status).toBe(HttpStatus.OK);

    // Step 3: Verify final state
    const final = await api.getLoan(loanId);
    expect(final?.data.status).toBe('APPROVED');
  });
});
```

### Pattern 2: Endpoint Test

```typescript
describe('PATCH /loans/:id/bulk-update', () => {
  let loanIds: string[];

  beforeEach(async () => { loanIds = await createLoans(5); });
  afterEach(async () => { await deleteLoans(loanIds); });

  test('should update multiple loans atomically', async () => {
    const response = await api.bulkUpdate(loanIds, { status: 'ACTIVE' });
    expect(response?.status).toBe(HttpStatus.OK);
    expect(response?.data.updated).toBe(5);
  });

  test('should enforce business rules', async () => {
    const response = await api.bulkUpdate(loanIds, { invalidField: 'value' });
    expect(response?.status).toBe(HttpStatus.UnprocessableEntity);
  });
});
```

### Pattern 3: Edge Cases

```typescript
describe('Edge Cases: Validation', () => {
  // ✅ TEST - Complex business validation
  test('should enforce cross-field business rules', async () => {
    const response = await api.createLoan({
      startDate: '2024-01-01',
      endDate: '2023-01-01', // Business rule violation
    });
    expect(response?.status).toBe(HttpStatus.BadRequest);
    expect(response?.data.errors).toEqual(
      expect.arrayContaining([
        expect.objectContaining({ field: 'endDate', code: 'INVALID_DATE_RANGE' }),
      ])
    );
  });

  // ❌ DON'T TEST - Schema validation (framework handles)
  // test('should reject missing required fields', ...) // SKIP
  // test('should reject invalid enum values', ...) // SKIP
});

describe('Edge Cases: Authorization', () => {
  test.each([
    { endpoint: 'POST /loans', call: () => api.createLoan(data, { noAuth: true }) },
    { endpoint: 'DELETE /loans/:id', call: () => api.deleteLoan(id, { noAuth: true }) },
  ])('should return 403 for $endpoint without auth', async ({ call }) => {
    const response = await call();
    expect(response?.status).toBe(HttpStatus.Forbidden);
  });
});
```

### Pattern 4: Query/Reporting

```typescript
describe('GET /reports/loan-portfolio', () => {
  let investor1: string, investor2: string;
  let loans: Loan[];

  beforeAll(async () => {
    investor1 = await createInvestor();
    investor2 = await createInvestor();
  });
  afterAll(async () => { await deleteInvestors([investor1, investor2]); });

  beforeEach(async () => { loans = await createLoans({ investor: investor1, count: 10 }); });
  afterEach(async () => { await deleteLoans(loans); });

  test('should calculate portfolio value correctly', async () => {
    const response = await api.getPortfolio(investor1);
    expect(response?.data.totalValue).toBe(expectedCalculatedValue);
  });

  test('should isolate data by investor', async () => {
    const portfolio1 = await api.getPortfolio(investor1);
    const portfolio2 = await api.getPortfolio(investor2);
    expect(portfolio1?.data.totalValue).not.toBe(portfolio2?.data.totalValue);
  });
});
```

## Common Patterns

### Async/Polling

```typescript
await expect.poll(async () => {
  const status = await api.getProcessStatus(processId);
  return status?.data.status;
}, { timeout: 10000, interval: 500 }).toBe('COMPLETED');
```

### Pagination

```typescript
const page1 = await api.getLoans({ limit: 10 });
const page2 = await api.getLoans({ limit: 10, nextToken: page1?.data.nextToken });

// Verify no duplicates
const ids1 = page1?.data.items.map((l) => l.id);
const ids2 = page2?.data.items.map((l) => l.id);
expect(ids1.some((id) => ids2.includes(id))).toBe(false);
```

### Direct DynamoDB Operations

```typescript
await dynamoUtil.batchPutItems(tableName, records);
await dynamoUtil.batchDeleteItems(tableName, keys);
```

### Setup Patterns

```typescript
// Shared data across all tests
beforeAll(async () => { sharedData = await createData(); });
afterAll(async () => { await deleteData(sharedData); });

// Fresh data per test (for isolation)
beforeEach(async () => { freshData = await createData(); });
afterEach(async () => { await deleteData(freshData); });

// Inline for simple tests
test('simple test', async () => {
  const data = await createData();
  try { /* test */ } finally { await deleteData(data); }
});
```

## Assertions Best Practices

```typescript
// Status codes
expect(response?.status).toBe(HttpStatus.Created);

// Partial object matching
expect(response?.data).toMatchObject({ id: expect.any(String), name: expectedName });

// Arrays
expect(response?.data.items).toHaveLength(expectedCount);
expect(response?.data.items.every((i) => i.status === 'ACTIVE')).toBe(true);

// Error responses
expect(response?.status).toBe(HttpStatus.BadRequest);
expect(response?.data.errors).toEqual(
  expect.arrayContaining([
    expect.objectContaining({ field: 'email', code: 'INVALID_FORMAT' }),
  ])
);
```

## Incremental Development

| Scenario                  | Action                                                      |
| ------------------------- | ----------------------------------------------------------- |
| Part of EXISTING workflow | Update existing workflow test; add endpoint test if complex |
| FIRST in new workflow     | Create workflow test with TODOs; mark "IN PROGRESS"         |
| NEXT in partial workflow  | Update workflow test; remove TODO                           |
| Complex standalone        | Create endpoint test (3-7 tests typical)                    |
| Simple utility            | Defer until used in workflow                                |

### Workflow Inventory Template

```typescript
/**
 * Customer Onboarding Workflow
 * Status: ⚠️ IN PROGRESS (2 of 4 steps)
 * Steps:
 *  1. ✅ Create account (POST /accounts)
 *  2. ✅ Verify email (POST /accounts/:id/verify)
 *  3. 📋 TODO: Complete KYC (POST /kyc) - TICKET-1234
 *  4. 📋 TODO: Activate account (PATCH /accounts/:id/activate) - TICKET-1235
 */
```

## Test Maintenance

| Change Type        | Action                                                                   |
| ------------------ | ------------------------------------------------------------------------ |
| Endpoint contract  | Update tests for new validation; update assertions if business-relevant  |
| Behavior change    | Update tests to match new behavior; add tests for new rules              |
| Deprecated/removed | Remove tests; update workflows; document in PR                           |
| Bug fix            | Add regression test if high-risk; skip trivial bugs                      |
| Performance        | Don't update if contract unchanged                                       |

## Avoiding Duplication

**Golden Rule**: Don't test the same concern at multiple levels.

- ✅ Unit tests verify validation logic → ❌ Skip validation in API tests
- ✅ Unit tests verify parsing/formatting → ❌ Skip in API tests
- ✅ API tests verify data isolation → ❌ Skip in unit tests (use mocks)
- ✅ API tests verify aggregation outcomes → Unit tests verify computation logic

**When in doubt**: Unit tests = implementation • API tests = business outcomes

## File Naming Standards

| Type      | Format                             | ✅ Good                       | ❌ Bad                    |
| --------- | ---------------------------------- | ----------------------------- | ------------------------- |
| Endpoint  | `[domain]-[operation].spec.ts`     | `loan-bulk-update.spec.ts`    | `loans.spec.ts`           |
| Edge Case | `[category].spec.ts`               | `validation.spec.ts`          | `loan-validation.spec.ts` |
| Workflow  | `[workflow-name]-workflow.spec.ts` | `onboarding-workflow.spec.ts` | `api-workflow.spec.ts`    |

## Quick Reference

| Test Type        | When                             | Count            | Location                                 |
| ---------------- | -------------------------------- | ---------------- | ---------------------------------------- |
| **Workflow**     | Multi-step user scenarios        | Scenario-based   | `workflows/[name]-workflow.spec.ts`      |
| **Endpoint**     | Complex logic, high-risk         | 3-12             | `endpoints/[domain]-[operation].spec.ts` |
| **Query/Report** | Aggregation, complex filters     | 3-7              | `endpoints/[domain]-[operation].spec.ts` |
| **Edge Case**    | Complex validation, auth samples | 1-3 per category | `edge-cases/[category].spec.ts`          |
| **Skip**         | Schema, standard CRUD, low-risk  | 0                | Don't write                              |

## Key Principles

✅ Value over coverage
✅ Integration over isolation
✅ Behavior over implementation
✅ Workflow-first approach
✅ Update existing tests, don't duplicate
✅ Test business logic, skip framework
✅ 3-12 tests for complex endpoints
✅ Use descriptive file names
