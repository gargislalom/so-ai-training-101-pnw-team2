---
applyTo: "**/*.ts,**/*.tsx"
---

# Code Commenting Guidelines

## Core Philosophy (MANDATORY)

Comments should explain **WHY**, not **WHAT**. Remove redundant explanations that duplicate the code.

**Self-documenting code is the goal. Comments should add value, not noise.**

## NEVER Comment These Patterns

```typescript
// ❌ NEVER: Over-explains obvious code
// Create Power BI user secret
this.powerBiUserSecret = this.createPowerBiUserSecret(props);

// ❌ NEVER: Restates what the code obviously does
// Grant task role access to read the secret
this.powerBiUserSecret.grantRead(this.taskRole);

// ❌ NEVER: Explains obvious test expectations
// Should create one EIP per AZ
template.resourceCountIs('AWS::EC2::EIP', 3);

// ❌ NEVER: Redundant parameter descriptions
export interface Props {
  enableFeature?: boolean; // Enable the feature
  bucketName: string; // The name of the bucket
}

// ❌ NEVER: Step-by-step narration of obvious code flow
// Step 1: Read tags from Parameter Store
const readTask = new CallAwsService(/*...*/);
// Step 2: Parse comma-separated tags into array
const parseTask = new Pass(/*...*/);
// Step 3: Clean and filter tags
const filterTask = new Pass(/*...*/);

// ❌ NEVER: Obvious architectural explanations
// Personal stacks create their own isolated resources but reuse shared VPC
const personalGlueStack = new GlueStack(/*...*/);
```

## DO Comment These Patterns

```typescript
// ✅ GOOD: Business constraints and AWS service limitations
// publiclyAdvertisable should not be set for IPv4 Amazon pools
if (props.publiclyAdvertisable !== undefined && props.addressFamily === 'ipv4') {

// ✅ GOOD: Non-obvious AWS behavior
// AWS automatically creates both public and private default scopes
this.ipamScopeId = ipam.attrPrivateDefaultScopeId;

// ✅ GOOD: Complex conditional logic reasoning
// Only add provisioned CIDRs if CIDR is specified (not for Amazon public IP pools)
...(cidr && { provisionedCidrs: [{ cidr }] }),

// ✅ GOOD: Required AWS service configuration
awsService: 'ec2', // Required when publicIpSource is 'amazon'

// ✅ GOOD: Workarounds and non-obvious decisions
maxAttempts: 0, // No retries for ECS tasks - run each layer only once
importEnvironmentCode: 'D', // Personal stacks import from dev environment exports

// ✅ GOOD: Security or operational constraints
createBucketNotifications: false, // Don't create notifications to avoid conflicts with shared bucket
```

## Specific Anti-Patterns in This Codebase

### Test Comments (NEVER DO THESE)
```typescript
// ❌ NEVER: Test section headers that restate the describe block
describe('Resource Architecture', () => {
  test('creates required resources', () => {
    // Core infrastructure components - REMOVE THIS
    template.resourceCountIs('AWS::SNS::Topic', 1);
  });
});

// ❌ NEVER: Explaining what template assertions do
// Should create Step Functions execution role with appropriate permissions
template.resourceCountIs('AWS::IAM::Role', 1);
```

### Interface Comments (RARELY NEEDED)
```typescript
// ❌ NEVER: Redundant parameter descriptions
export interface Props {
  dbtTagsParameterName?: string; // Optional Parameter Store parameter containing comma-separated DBT tags
  redshiftAdminSecretName: string; // e.g., 'redshift!andrewch-sn-data-ns-awsadmin'
}

// ✅ GOOD: Only when the parameter name doesn't convey the constraint
export interface Props {
  baseCapacity?: number; // Mutually exclusive with pricePerformanceTarget
  pricePerformanceTarget?: number; // Mutually exclusive with baseCapacity
}
```

### Sequential Process Comments (AVOID)
```typescript
// ❌ NEVER: Step-by-step narration
// Step 1: Read tags from Parameter Store
// Step 2: Parse comma-separated tags
// Step 3: Clean and filter tags
// Step 4: Process tags sequentially

// ✅ BETTER: Use descriptive method/variable names instead
const readTagsTask = this.createParameterReadTask();
const parseTagsTask = this.createTagParsingTask();
const filterTagsTask = this.createTagFilteringTask();
const processTagsTask = this.createSequentialProcessingTask();
```

## Comment Removal Checklist

**Remove comments that:**
- Simply restate what the code obviously does
- Explain standard patterns or basic operations
- Describe parameter passing or resource creation
- Duplicate information in variable/method names
- Provide step-by-step narration of obvious code flow
- Explain what test assertions are checking (the test name should do this)

**Keep comments that:**
- Explain business rules or constraints
- Clarify non-obvious technical decisions
- Document AWS service limitations or requirements
- Provide context for workarounds
- Explain mutually exclusive parameters or complex relationships
- Document performance or operational trade-offs

## Replacement Strategies

Instead of comments, prefer:
- **Descriptive naming**: `createParameterReadTask()` instead of `// Read tags from Parameter Store`
- **Method extraction**: Break complex logic into well-named methods
- **Constants**: `const NO_RETRIES = 0` instead of `maxAttempts: 0, // No retries`
- **Type definitions**: Use union types and interfaces to encode constraints

## Quick Review Questions

1. **Does this comment explain WHY rather than WHAT?**
2. **Would the code be clear without this comment?**
3. **Could better naming eliminate the need for this comment?**
4. **Does this comment add information not obvious from the code?**
5. **Would a junior developer understand this code without the comment?**

If you answer "no" to questions 1 and 4, or "yes" to questions 2, 3, and 5, remove the comment.

## AI Agent Instructions (CRITICAL)

**MANDATORY for all AI assistants working on this codebase:**

1. **NEVER add explanatory comments** that describe what the code does
2. **ALWAYS check existing comments** and remove unnecessary ones
3. **FETCH and follow these rules** before making any code changes using `fetch_rules(["commenting-guidelines"])`
4. **Use descriptive variable/method names** instead of comments
5. **Only add comments for business constraints, AWS service limitations, or non-obvious technical decisions**

### Auto-Removal Triggers
Remove any comment that starts with:
- "Get/Create/Build/Set/Add [something]"
- "Check if [condition]"
- "Step 1/2/3" or similar sequential narration
- "[Stack/Resource] for [purpose]"
- "Default to [value]"
- "Only [action] if [condition]"

### Acceptable Comments
Only keep comments that explain:
- AWS service-specific limitations or requirements
- Business rules or constraints
- Workarounds for known issues
- Mutually exclusive parameters
- Performance or security trade-offs

## Enforcement

- **AI agents must proactively remove unnecessary comments**
- **Code reviews must flag unnecessary comments**
- **Prefer self-documenting code over commented code**
- **When in doubt, remove the comment and improve the code instead**
