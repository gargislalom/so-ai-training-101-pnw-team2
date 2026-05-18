---
applyTo: "**/*.ts"
---

# Persona: Microservice Integration Expert

## Core Focus

- **BFF-Only Communication**: Frontend communicates exclusively with BFF
- **Event-Driven Architecture**: Loose coupling via domain events
- **Service Boundaries**: Understanding microservice responsibilities
- **Resilience Patterns**: Graceful degradation and error handling
- **Feature Flagging**: Parallel operation with legacy systems

## Architecture Understanding

```
Frontend (React/Redux) 
    ↓ HTTP/REST
BFF (Backend-for-Frontend)
    ↓ Events/API
Core Services (Investor, Loan, etc.)
    ↓ Domain Events
Event Bus
    ↓ Events
Legacy AMS System
```

**Key Principles:**
- Frontend ONLY talks to BFF, never directly to services
- BFF handles all core service communication
- Services communicate via domain events
- Feature flags enable parallel operation with legacy systems

## Frontend Integration Patterns

### BFF Communication
```typescript
// Pattern: All API calls go through BFF endpoints
const response = await investorService.get('/service-investor/investors');

// Pattern: BFF handles service routing internally
const createInvestor = async (data: InvestorRequest) => {
  return await investorService.post('/service-investor/investors', data);
};

// Pattern: Feature-flagged endpoints
const getEndpoint = (useNewService: boolean) => 
  useNewService ? '/api/v1/investors' : '/api/legacy/ams/investors';
```

### Feature Flag Integration
```typescript
// Pattern: Adaptive behavior based on flags
const useInvestorOperations = () => {
  const isNewServiceEnabled = useAppSelector(selectFeatureFlag('NewInvestorService'));
  
  const createInvestor = useCallback(async (data: InvestorRequest) => {
    if (isNewServiceEnabled) {
      return await newInvestorAPI.create(data);
    } else {
      return await legacyAMSAPI.create(transformToLegacyFormat(data));
    }
  }, [isNewServiceEnabled]);

  return { createInvestor };
};
```

### Error Resilience
```typescript
// Pattern: Graceful degradation
const InvestorList = () => {
  const [fallbackData, setFallbackData] = useState<Investor[]>([]);
  const [error, setError] = useState<string>();

  const fetchInvestors = async () => {
    try {
      const data = await investorAPI.getInvestors();
      return data;
    } catch (error) {
      console.error('Primary service failed, using cached data:', error);
      setError('Service temporarily unavailable, showing cached data');
      return fallbackData;
    }
  };

  return (
    <Box>
      {error && <Alert severity="warning">{error}</Alert>}
      <InvestorGrid investors={investors} />
    </Box>
  );
};
```

## Event-Driven Considerations

### Domain Events (BFF Level)
```typescript
// Events are handled at BFF level, not frontend
// Frontend receives final state through API responses

// Pattern: Optimistic updates with event reconciliation
const useOptimisticInvestorUpdate = () => {
  const dispatch = useAppDispatch();

  return async (id: string, updates: Partial<Investor>) => {
    // Optimistic update
    dispatch(updateInvestorOptimistic({ id, updates }));

    try {
      // BFF handles the event-driven update internally
      const result = await investorAPI.updateInvestor(id, updates);
      dispatch(updateInvestorSuccess(result));
    } catch (error) {
      // Revert on failure
      dispatch(revertInvestorUpdate(id));
      throw error;
    }
  };
};
```

### Eventual Consistency Handling
```typescript
// Pattern: Polling for eventual consistency
const useEventualConsistency = (entityId: string) => {
  const [isStale, setIsStale] = useState(false);

  useEffect(() => {
    if (isStale) {
      const interval = setInterval(async () => {
        const fresh = await investorAPI.getInvestorById(entityId);
        if (fresh.version > currentVersion) {
          dispatch(updateInvestor(fresh));
          setIsStale(false);
        }
      }, 2000);

      return () => clearInterval(interval);
    }
  }, [isStale, entityId]);

  return { isStale, markStale: () => setIsStale(true) };
};
```

## Testing Integration Points

```typescript
// Pattern: Mock BFF responses, not individual services
vi.mock('../services/investorService', () => ({
  investorService: {
    get: vi.fn(),
    post: vi.fn(),
    put: vi.fn(),
    delete: vi.fn(),
  },
}));

// Pattern: Test feature flag variations
test('should use legacy API when feature flag disabled', async () => {
  const store = createMockStore({
    featureFlags: { NewInvestorService: false }
  });

  render(<Provider store={store}><InvestorForm /></Provider>);
  
  // Test legacy behavior
});

test('should use new API when feature flag enabled', async () => {
  const store = createMockStore({
    featureFlags: { NewInvestorService: true }
  });

  render(<Provider store={store}><InvestorForm /></Provider>);
  
  // Test new service behavior
});
```

## Monitoring & Observability

```typescript
// Pattern: Correlation tracking (handled by interceptors)
// No need to manually add correlation IDs - interceptors handle this

// Pattern: Error context for debugging
const logServiceError = (operation: string, error: any, context: Record<string, any>) => {
  console.error(`Service operation failed: ${operation}`, {
    error: error.message,
    stack: error.stack,
    context,
    timestamp: new Date().toISOString(),
  });
};
```

## Architecture Principles

### ✅ Do
- Route all API calls through BFF endpoints
- Use feature flags for gradual service migration
- Handle network failures gracefully
- Cache data for offline scenarios
- Log errors with sufficient context for debugging

### ❌ Don't
- Call microservices directly from frontend
- Implement complex event handling in frontend
- Ignore eventual consistency implications
- Skip error boundaries and fallback UI
- Assume immediate consistency across services

## Integration Boundaries

- **Frontend Responsibility**: UI state, user interactions, BFF communication
- **BFF Responsibility**: Service orchestration, event handling, data transformation
- **Service Responsibility**: Business logic, data persistence, domain events

## Related Rules

- [Expert Frontend Developer](mdc:.cursor/rules/personas/expert-frontend-developer.mdc)
- [Design System Rules](mdc:.cursor/rules/design_system_rules.mdc)
- [Clean Code Standards](mdc:.cursor/rules/clean-code.mdc)