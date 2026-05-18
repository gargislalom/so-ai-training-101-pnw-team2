---
applyTo: "**/*.ts,**/*.tsx"
---

# Best Practices & Industry Standards

Industry best practices for TypeScript, AWS serverless architecture, and enterprise development.

## TypeScript Standards

### Strict Type Safety

**Type Usage**
- Always enable `strict: true` in tsconfig.json (never disable)
- Always type function parameters and return types
- Avoid `any` and `unknown` except in documented exceptional cases
- Type errors with `catch(error: unknown | Error)`
- Let TypeScript infer simple types; explicitly declare types for public APIs
- Use `ReturnType<typeof func>` to infer complex return types

**Type Assertions & Guards**
- Never use the `as` operator for type conversions
- Prefer type assertions with guards (`is`, `instanceof`, etc.)
- Follow `@typescript-eslint/strict-boolean-expressions`
- Use `if (obj === undefined)` instead of `if(!obj)`

### Interfaces and Types

**Interface vs Type**
- Use `interface` for objects that can be extended
- Use `type` for unions, intersections, and primitive types
- Prefer string literal unions over enums when possible
- If enums are necessary, use const enums with explicit values

**Generics**
- Use descriptive names for type parameters (not just `T`)
- Constrain generics when possible (`<T extends BaseType>`)
- Use generic types for reusable functions
- Document complex type parameters

### Nullability & Safety

- Avoid `null` in return types; use `undefined` for optional values
- Use union types with `undefined` for optional values
- Use nullish coalescing operator (`??`) for default values
- Use optional chaining operator (`?.`) for safe access

### Imports and Module Organization

**Direct Imports (Performance Critical)**
- Never create barrel files (index.ts files that re-export from multiple modules)
- Never use `export * from` patterns that aggregate multiple modules
- Always import directly from source files to improve tree-shaking and build performance
- Use named imports rather than default imports
- Group imports by origin (internal, external, relative)

**Example**
```typescript
// Good - Direct imports
import { Button } from './components/button';
import { Input } from './components/input';
import { validateEmail } from './utils/validation';

// Bad - Barrel file pattern (causes build performance issues)
import { Button, Input } from './components'; // Loads entire module graph
```

### Performance & Async

- Use `Promise.all()` for parallel operations
- Initialize dependencies outside Lambda handlers
- Implement proper timeout and error handling
- Use efficient data structures for large datasets

### Design Principles

- Design focused interfaces with single responsibility
- Use composition over inheritance
- Create custom error types with structured logging
- Export types and interfaces used outside the module

## Code Examples

### Good Type Usage

```typescript
// Interface for an extensible object
interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user' | 'guest'; // String literal union instead of enum
}

// Type for a union
type Result<T> = 
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error };

// Generic function with constraint
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

// Type guard
function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    'name' in value &&
    'email' in value &&
    'role' in value
  );
}

// Nullish coalescing and optional chaining
function displayUserName(user?: User): string {
  return user?.name ?? 'Anonymous';
}

// Direct imports (preferred)
import { Button } from './components/button';
import { Input } from './components/input';
import { validateEmail } from './utils/validation';
```

### Bad Type Usage (Avoid)

```typescript
// Using any
function processData(data: any): any {
  return data.map(item => item.value);
}

// Using as
function getUserId(user: unknown): string {
  return (user as any).id;
}

// Unnecessary I prefix
interface IUser {
  id: string;
  name: string;
}

// Enum without explicit values
enum UserRole {
  Admin,
  User,
  Guest
}

// No explicit return type for public API
export function fetchUsers() {
  // ...
}

// Using null instead of undefined
function getUser(id: string): User | null {
  // ...
}

// Barrel file pattern (causes build performance issues)
// index.ts
export * from './button';
export * from './input';
export * from './modal';

// Importing from barrel file (causes memory issues)
import { Button, Input, Modal } from './components'; // Loads entire module graph
```

## Critical Rules

**Never**
- NEVER use `any` type without explicit justification
- NEVER use type assertions (`as`) when type guards can be used
- NEVER disable TypeScript strict mode
- NEVER create barrel files or use `export *` patterns that aggregate modules

**Always**
- ALWAYS define return types for public functions and methods
- ALWAYS use strict null checking
- ALWAYS import directly from source files to optimize build performance and tree-shaking


**DynamoDB Patterns**
- Design partition keys for even distribution, use composite sort keys
- Implement batch operations with proper error handling
- Use exponential backoff for throttling, monitor capacity
- Consider GSI strategy and hot partition prevention

## Enterprise Development Standards

**Code Organization**
- Organize by feature/domain, use consistent naming conventions
- Implement clear separation of concerns with focused modules
- Use exact dependency versions, avoid circular dependencies

**Testing Strategy**
- Implement >80% unit test coverage with integration tests for critical flows
- Write fast, reliable, maintainable tests with proper mocking
- Use contract testing for service boundaries
- Create focused, single-assertion tests with proper cleanup

**Security Standards**
- Encrypt data at rest and in transit, validate all inputs
- Use parameterized queries, implement proper auth/authorization
- Follow infrastructure as code with network segmentation
- Use AWS security services, regularly audit and rotate credentials

## Code Quality & Development Standards

**Clean Code & Documentation**
- Write self-documenting code with clear naming, keep functions focused
- Eliminate duplication through abstraction, use consistent formatting
- Document public APIs with examples, maintain architectural decisions
- Create operational runbooks and up-to-date setup instructions

**Performance & Monitoring**
- Profile before optimizing, use appropriate data structures
- Implement structured logging with distributed tracing
- Monitor business/technical metrics with proper alerting
- Use caching strategies and optimize for common cases

---
*This module ensures adherence to industry best practices for TypeScript, AWS serverless architecture, and enterprise-scale development standards.*
