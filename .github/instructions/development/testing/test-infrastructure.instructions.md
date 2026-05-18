---
applyTo: "**/*.test.ts,**/*.spec.ts"
---

# Test Infrastructure (TI) Guide

## Overview

Test Infrastructure (TI) mimics external services by stubbing AWS resources, enabling isolated microservice testing with fast feedback loops.

**Also Known As**: Test Scaffolding, Mock TI, TI

## Core Philosophy

**Isolate services pre-merge** to enable focused, deterministic functional testing.

**Focus on**: Service isolation • Fast feedback • Deterministic tests • Pre-merge validation
**Skip**: Complex dependency logic • Real service interactions • Production-like environments

### Key Principles

- **Independence**: Teams develop and test without waiting for other services
- **Speed**: Tests run in minutes, not hours—no cross-service latency
- **Determinism**: Tests control all inputs/outputs, eliminating flaky behavior from shared data
- **Gating**: Tests must pass before merging; broken code can't impact other teams
- **Simplicity**: TI stubs return controlled responses—don't replicate real service logic
- **Contract alignment**: TI responses must match real service contracts

## Decision Framework

### When to Use TI

```
Does your service call external services during data flow?
├─ YES: Does it need to validate/fetch data from another service?
│   └─ YES → Create TI endpoint to stub that service's response
├─ YES: Does it publish to SNS/SQS consumed by other services?
│   └─ YES → Create TI subscriber to capture and validate output
└─ NO: Service is self-contained
    └─ TI not needed for this interaction
```

### Use TI For

| Scenario | TI Approach |
|----------|-------------|
| Service calls external API | Stub API endpoint in TI |
| Service publishes to SNS topic | TI SQS queue subscribes; read messages for validation |
| Service triggered by SNS/SQS | TI publishes trigger event |
| Service reads from external DynamoDB | Stub with TI DynamoDB table |
| Service uploads to external S3 | TI S3 bucket captures uploads |

### Don't Use TI For

| Scenario | Use Instead |
|----------|-------------|
| Unit testing internal logic | Unit tests with mocks |
| Testing real service integrations | Journey/E2E tests in integrated environment |
| Production environments | TI is never deployed to production |
| Testing TI itself | TI is infrastructure, not business logic |

### Test Pyramid Position

```
        /\
       /  \  Journey Tests (integrated environment)
      /----\
     /      \  API/Functional Tests (with TI) ← You are here
    /--------\
   /          \  Unit Tests (mocked dependencies)
  --------------
```

TI enables deep functional testing at the service level, reducing reliance on slow, flaky E2E tests.

## ⚠️ CRITICAL: Shared CDK Directory

The `cdk/` directory is used by BOTH application and TI stacks. TI changes can break production infrastructure.

**Safety Rules:**
- Review all changes to shared CDK files before committing
- Test TI changes in isolation before merging
- Use feature branches for all TI development
- Verify both stacks deploy successfully
- Never make TI changes directly to main/master

## Directory Structure

### CDK Directory (Shared with Application Stack)

| File | Purpose |
|------|---------|
| `cdk/src/app.ts` | Incorporates TI resources into build |
| `cdk/src/configs/deployment-config.ts` | Configuration values (affects both stacks) |
| `cdk/src/configs/environment-config.ts` | Environment TI inclusion/exclusion |
| `cdk/src/stacks/constructs/ti-shared.ts` | Auxiliary TI AWS resources |
| `cdk/src/stacks/test-infrastructure-stack.ts` | TI modules and lambdas |

### Mock-TI Directory (Handler Code)

```
mock-ti/
├── ti-api-routes.json          # API Gateway route definitions
├── exampleCognito/handler.js   # Cognito handler example
├── exampleIam/handler.js       # IAM handler example
├── exampleInsecure/handler.js  # Insecure endpoint example
├── exampleTiDlqHandler/        # DLQ handler example
├── exampleTiDynamoDBStream/    # DynamoDB stream example
├── exampleTiS3Handler/         # S3 handler example
└── exampleTiSqsAsync/          # SQS async example
```

**Rule**: All TI Lambda handler code must be in `mock-ti/` directory.

## Creating New TI Endpoints

1. Copy an existing example folder (e.g., `exampleIam/`)
2. Rename to your endpoint name
3. Modify `handler.js` to return desired response
4. Update `mock-ti/ti-api-routes.json` with path and handler folder name

```
mock-ti/
├── yourNewEndpoint/
│   └── handler.js
└── ti-api-routes.json
```

## Resource Placement

| Resource Type | Location |
|---------------|----------|
| Lambda handler code | `mock-ti/` directory |
| Lambda instantiation | `cdk/src/stacks/test-infrastructure-stack.ts` |
| S3 bucket | `cdk/src/stacks/constructs/ti-shared.ts` |
| SNS topic | `cdk/src/stacks/constructs/ti-shared.ts` |
| DynamoDB table | `cdk/src/stacks/constructs/ti-shared.ts` |
| Lambda execution role | `cdk/src/stacks/constructs/ti-shared.ts` |
| EventBridge EventBus | `cdk/src/stacks/constructs/ti-shared.ts` |
| SQS Queue | `MessageModule` in test-infrastructure-stack.ts |
| SNS Subscription | `MessageModule` in test-infrastructure-stack.ts |
| DLQ | `MessageModule` in test-infrastructure-stack.ts |

## Deployment

### CI/CD (Recommended)

- TI stack deploys automatically on feature/fix branch commits
- Updates only when TI resources change
- Essential for test data management strategy

### Local Deployment

Check your repo's `package.json` for available commands (e.g., `npm run deploy:ti`).

**Note**: Some repos may have local deployment limitations where only CI/CD deployment works. If you encounter errors like "cannot read pipeline branch name", use CI/CD instead.

### URL Pattern

When TI is enabled, REST API base path gets `-ti` suffix:
```
https://api.dev.example.com/service-branch-name-ti/
```

## AWS Console Access

1. Log into AWS Dev account
2. Navigate to CloudFormation
3. Search for branch name or ticket number
4. Find two stacks: service stack and TI stack
5. **Resources tab**: All TI stack resources
6. **Outputs tab**: CDK stack outputs

## Code Examples

### Handler Example

TI handlers return controlled responses matching real service contracts:

```javascript
/// @ts-check
/**
 * Route: GET /loans/{loanId}
 * TI handler mocking external-service GET /loans/{loanId} endpoint.
 *
 * IMPORTANT: Keep data in sync with test hooks (e.g., TestData.TI in hooks.ts)
 */
exports.handler = async function (event) {
  const loanId = event.pathParameters?.loanId;

  // Mock data - matches real service response format
  const loansMap = {
    'loan-001': { loanId: 'loan-001', status: 'ACTIVE', amount: 100000 },
    'loan-002': { loanId: 'loan-002', status: 'CLOSED', amount: 50000 },
  };

  const loan = loansMap[loanId];

  if (!loan) {
    return {
      statusCode: 404,
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ message: 'Loan not found', errorCode: 404 }),
    };
  }

  return {
    statusCode: 200,
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ result: loan }),
  };
};
```

### ti-api-routes.json Schema

```json
[
  {
    "fullPath": "/loans",
    "httpMethod": "get",
    "security": [{ "iam": [] }],
    "handlerName": "tiGetLoans"
  },
  {
    "fullPath": "/loans/{loanId}",
    "httpMethod": "get",
    "security": [{ "iam": [] }],
    "handlerName": "tiGetLoanById"
  }
]
```

| Field | Description |
|-------|-------------|
| `fullPath` | API Gateway path (supports `{param}` placeholders) |
| `httpMethod` | HTTP method (`get`, `post`, `put`, `delete`) |
| `security` | Auth type: `[{ "iam": [] }]` for IAM, `[{ "cognito": [] }]` for Cognito |
| `handlerName` | Folder name in `mock-ti/` containing `handler.js` |

### Service → TI Wiring (app.ts)

The service is configured to call TI instead of real services in `cdk/src/app.ts`:

```typescript
let tiStack: TestInfrastructureStack | undefined;
if (deploymentConfig.resource.testInfrastructure) {
  tiStack = new TestInfrastructureStack(app, StackId.TEST_INFRASTRUCTURE, {
    deploymentConfig: getTiDeploymentConfig(deploymentConfig),
    environmentConstruct,
  });

  // Override external service URLs to use TI mocks
  deploymentConfig.service.loanServiceBaseUrl = tiStack.tiApiBaseUrl;
  deploymentConfig.service.externalAdapterBaseUrl = tiStack.tiApiBaseUrl;

  // Override SNS topic ARNs to use TI topics
  deploymentConfig.external.eventTopicArn = tiStack.tiEventTopicArn;
}
```

**Key pattern**: When `testInfrastructure` is enabled, override `deploymentConfig` URLs/ARNs to point to TI resources.

### Test Data Management

TI data is typically defined in two places:

1. **Handler code** - Static mock data directly in `handler.js`
2. **Test hooks** - Shared test data in `service/automated_tests/service_tests/utils/hooks/`

**Keep data in sync**: Handler comments should reference the test hooks file:
```javascript
// IMPORTANT: Keep data in sync with TestData.TI in documentImport.hooks.ts
```

## Troubleshooting

### Common Issues

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Service calls real service instead of TI | Wiring not applied in `app.ts` | Verify `deploymentConfig` URLs are overridden when TI is enabled |
| TI returns unexpected response format | Response structure doesn't match real service | Compare TI response with real service contract; check `result` wrapper |
| 404 from TI endpoint | Route not in `ti-api-routes.json` or path mismatch | Verify `fullPath` matches exactly; check `{param}` placeholders |
| Auth failures calling TI | Security type mismatch | Ensure `security` in routes matches how service authenticates |
| Tests pass locally but fail in CI | TI not deployed or URLs incorrect | Check CI logs for TI stack deployment; verify `-ti` suffix in URL |

### Debugging Steps

1. **Verify TI is enabled**: Check `deploymentConfig.resource.testInfrastructure` is `true`
2. **Check URL override**: Log `deploymentConfig.service.*BaseUrl` to confirm TI URLs
3. **Test TI endpoint directly**: Call TI API Gateway URL manually to verify response
4. **Compare contracts**: Diff TI response against real service response format
5. **Add handler logging**: Log incoming event and outgoing response in TI handlers:
   ```javascript
   exports.handler = async function (event) {
     console.log('TI Handler - Incoming event:', JSON.stringify(event, null, 2));
     console.log('Path params:', event.pathParameters);
     console.log('Query params:', event.queryStringParameters);
     
     // ... handler logic ...
     
     const response = { statusCode: 200, body: JSON.stringify({ result: data }) };
     console.log('TI Handler - Outgoing response:', JSON.stringify(response, null, 2));
     return response;
   };
   ```
6. **Check CloudWatch logs**: TI Lambda logs are in CloudWatch under `/aws/lambda/{ti-stack-name}-{handlerName}`

## Best Practices

### Code Organization
- All TI Lambda handlers in `mock-ti/`
- Consistent naming between folders and API routes
- Use shared constructs for common patterns
- Document data sync requirements in handler comments

### Safety
- Isolate TI changes from application stack changes
- Review changes to `cdk/src/configs/` carefully
- Test both stacks deploy successfully
- Document modifications to shared CDK files

### Resource Isolation
- TI does not modify service stack defaults
- TI resources are separate from service resources
- Configuration determines TI inclusion in builds
- Service stack configured to communicate with TI stack when enabled

## Checklist

- [ ] Handler returns response matching real service contract
- [ ] Route added to `ti-api-routes.json` with correct path/method/security
- [ ] Service URLs overridden in `app.ts` when TI enabled
- [ ] Test data synced between handler and test hooks
- [ ] Both stacks deploy successfully
- [ ] Tests pass with TI enabled
