---
applyTo: "**"
---

# Follow Existing Patterns - MANDATORY

**Philosophy**: This codebase has established, battle-tested patterns. Creating new components or patterns when existing ones can be adapted is a **REJECTION-LEVEL OFFENSE**.

## ⚠️ CRITICAL RULE

**BEFORE creating ANY component, state slice, hook, or service:**
1. Search `components/common/` for existing components
2. Search `features/` for similar feature components
3. Check `slices/` for similar state patterns
4. Review `hooks/` for existing data-fetching hooks
5. Examine `services/` for API communication patterns

**If something similar exists: USE IT. DO NOT RECREATE.**

---

## Reusable Components Inventory

### Layout Components (`components/layout/`)

#### AppLayout
- **Purpose**: Main app container with header, drawer, content area
- **Use For**: Top-level page wrapper
- **Pattern**: Handles navigation, auth, theming

#### BaseDrawer
- **Purpose**: Consistent side panel with title, content, actions
- **Use For**: Filter drawers, detail panels, forms in side panel
- **Props**: `isOpen`, `onClose`, `title`, `children`, `actions` (primary/secondary/tertiary)
- **Pattern**: Three-button action pattern (filled/outlined/text)

#### Header
- **Purpose**: Top navigation bar with logo, search, user menu
- **Use For**: App header (singleton)
- **Pattern**: Includes EnvironmentChip, SearchBar, UserAvatar

#### NavigationDrawer
- **Purpose**: Collapsible left sidebar navigation
- **Use For**: Main navigation menu
- **Pattern**: Feature-based nav items with icons

#### SubHeader
- **Purpose**: Breadcrumb and page title area
- **Use For**: Secondary navigation below header
- **Pattern**: Uses `breadcrumbUtils` for hierarchy

#### EnvironmentBanner
- **Purpose**: Shows current environment (dev/staging/prod)
- **Use For**: Environment awareness
- **Pattern**: Color-coded by environment

#### SystemDownBanner
- **Purpose**: Maintenance/outage notification
- **Use For**: System status messaging
- **Pattern**: Dismissible banner at top

#### UploadProgressBanner
- **Purpose**: File upload progress indicator
- **Use For**: Document/file upload feedback
- **Pattern**: Progress bar with status

#### LoadingSpinner
- **Purpose**: Centered loading indicator
- **Use For**: Page-level loading states
- **Pattern**: Full-page or section overlay

### Common Components (`components/common/`)

#### CpTable
- **Purpose**: Feature-rich data table with sorting, search, sticky columns
- **Use For**: ANY tabular data display
- **Props**: `columns`, `rows`, `variant` ('default'|'loan'|'loanDetail'), `onSort`, `searchable`
- **Pattern**: Sticky first column, sortable headers, built-in search
- **❌ DO NOT**: Create custom table components - extend CpTable

#### PaginatedTableWrapper
- **Purpose**: Wraps CpTable with pagination controls
- **Use For**: Large datasets requiring pagination
- **Pattern**: Handles page state, items per page

#### ConfirmationDialog
- **Purpose**: Standard confirmation modal
- **Use For**: Delete/destructive action confirmations
- **Props**: `open`, `title`, `message`, `onConfirm`, `onCancel`
- **Pattern**: Primary (confirm) and secondary (cancel) actions

#### DetailModal
- **Purpose**: Modal for displaying detail views
- **Use For**: Entity detail overlays
- **Pattern**: Full-width modal with close button

#### Status Chips (Shared Styles)

All status chips use `chipStyles.ts` for consistency:

- **ActiveChip**: Entity is active
- **AddedChip**: Entity was added
- **DroppedChip**: Entity was dropped
- **HoldChip**: Entity on hold
- **StatusChip**: Generic status display
- **UndropChip**: Entity was un-dropped
- **ActivateChip**: Activation indicator

**Pattern**: All chips use `getChipStyles(theme)` helper
**❌ DO NOT**: Create new chip variants - use existing or extend chipStyles.ts

#### FileUploadPanel
- **Purpose**: Drag-and-drop file upload
- **Use For**: Document upload interfaces
- **Pattern**: Handles file validation, preview

#### NoResultsBox
- **Purpose**: Empty state message
- **Use For**: Tables/lists with no data
- **Pattern**: Friendly "no results" message with icon

#### SkeletonCell
- **Purpose**: Loading placeholder for table cells
- **Use For**: Table loading states
- **Pattern**: MUI Skeleton variant

#### UserAvatar
- **Purpose**: User profile avatar with fallback
- **Use For**: User identification in UI
- **Pattern**: Shows initials if no image

#### CommentSection / CommentsIcon
- **Purpose**: Comment display and indicator
- **Use For**: Entity comments
- **Pattern**: Integrated with commentsSlice

#### DynamicHighlightedText
- **Purpose**: Text with search term highlighting
- **Use For**: Search results
- **Pattern**: Highlights query terms

### Feature Components (`features/`)

**NOTE**: These are feature-specific but demonstrate reusable patterns:

- **FilterDrawer**: Common pattern in poolGroup, documentManagement, search
- **ActionsMenu**: Common pattern for row actions
- **Dialog Components**: Delete, Assign, Drop patterns are reusable structures

---

## Redux State Management Patterns

### State Slice Structure

**MANDATORY PATTERN** - ALL slices MUST follow this structure:

```typescript
import { createSlice, PayloadAction } from '@reduxjs/toolkit';
import { RequestState } from '../enums/RequestState';
import { EntityType } from '../models/EntityType';

export interface EntityState {
  data: EntityType[];                 // Simple array, NOT normalized
  fetchAllStatus: RequestState;       // Use RequestState enum
  fetchByIdStatus: RequestState;      // If fetching individual items
  error?: string | Error;             // Union type for errors
  
  // Additional operation statuses follow same pattern
  createStatus?: RequestState;
  updateStatus?: RequestState;
  deleteStatus?: RequestState;
}

const initialState: EntityState = {
  data: [],
  fetchAllStatus: RequestState.Uninitialized,
  fetchByIdStatus: RequestState.Uninitialized,
};
```

**❌ REJECT**: 
- Normalized state (e.g., `{ [id: string]: Entity }`)
- Custom boolean flags (e.g., `loading: boolean`)
- Inconsistent error types (e.g., `error: string | null`)

### Action Creators Pattern

**MANDATORY PATTERN** - Manual thunk actions:

```typescript
export const retrieveEntitiesAction = () => async (dispatch: AppDispatch) => {
  try {
    dispatch(fetchEntitiesInit());
    const response = await getEntities();
    dispatch(fetchEntitiesSuccess(response));
  } catch (error) {
    const errorMessage = error instanceof Error ? error.message : 'Failed to fetch';
    dispatch(fetchEntitiesError(errorMessage));
    throw error;
  }
};
```

**OR** use `createAsyncThunk` - but **NEVER MIX** both patterns in same slice.

### Selectors Pattern

**MANDATORY PATTERN** - Basic, typed selectors:

```typescript
export const selectEntities = (state: RootState) => state.entities.data;
export const selectEntitiesLoading = (state: RootState) => 
  state.entities.fetchAllStatus === RequestState.Loading;
export const selectEntitiesError = (state: RootState) => state.entities.error;
export const selectEntitiesFetchStatus = (state: RootState) => 
  state.entities.fetchAllStatus;
```

**❌ REJECT**: Complex computed selectors without memoization

---

## Custom Hooks Patterns

### Data-Fetching Hook Pattern

**MANDATORY PATTERN** - Use this exact structure:

```typescript
import { useEffect } from 'react';
import { useAppDispatch, useAppSelector } from './reduxHooks';
import { RequestState } from '../enums/RequestState';
import {
  retrieveEntitiesAction,
  selectEntities,
  selectEntitiesFetchStatus,
  selectEntitiesError,
} from '../slices/entitySlice';

export const useEntities = () => {
  const dispatch = useAppDispatch();
  
  const entities = useAppSelector(selectEntities);
  const fetchStatus = useAppSelector(selectEntitiesFetchStatus);
  const error = useAppSelector(selectEntitiesError);
  const isLoading = fetchStatus === RequestState.Loading;
  const hasError = fetchStatus === RequestState.Error;

  useEffect(() => {
    if (fetchStatus === RequestState.Uninitialized) {
      dispatch(retrieveEntitiesAction());
    }
  }, [fetchStatus, dispatch]);

  return {
    entities,
    isLoading,
    hasError,
    error,
    fetchStatus,
  };
};
```

**❌ REJECT**:
- Using plain `useDispatch` and `useSelector` (use `useAppDispatch`/`useAppSelector`)
- Not checking `Uninitialized` state before fetching
- Returning inconsistent object shapes

### Redux Hooks

**MANDATORY** - Always import from `hooks/reduxHooks.ts`:

```typescript
import { useAppDispatch, useAppSelector } from './reduxHooks';

// ❌ NEVER:
import { useDispatch, useSelector } from 'react-redux';
```

---

## MUI Styling Patterns

### Styled Components Pattern

**MANDATORY PATTERN** - Use slot-based naming:

```typescript
import { styled, Box } from '@mui/material';

const ComponentRoot = styled(Box, {
  name: 'ComponentName',
  slot: 'Root',
})(({ theme }) => ({
  padding: theme.spacing(2),
  backgroundColor: theme.palette.background.paper,
  [theme.breakpoints.down('sm')]: {
    padding: theme.spacing(1),
  },
}));
```

### SX Prop Pattern

**MANDATORY** - Use for inline, dynamic styles:

```typescript
<Box sx={{
  display: { xs: 'block', md: 'flex' },
  gap: 2,
  p: 2,
  bgcolor: 'background.default'
}} />
```

### Shared Styles Pattern

**MANDATORY** - Extract reusable styles to separate files:

```typescript
// ComponentName.styles.ts
export const useComponentStyles = () => {
  const theme = useTheme();
  return {
    container: {
      padding: theme.spacing(2),
      // ...
    },
  };
};
```

**Example**: See `chipStyles.ts` for chip components

### Theme Values

**MANDATORY** - Always use theme tokens:

```typescript
// ✅ DO:
color: theme.palette.primary.main
padding: theme.spacing(2)
fontSize: theme.typography.h6.fontSize

// ❌ NEVER:
color: '#F7CA79'
padding: '16px'
fontSize: '24px'
```

---

## Component Creation Checklist

**Before creating a NEW component:**

- [ ] Searched `components/common/` - nothing exists?
- [ ] Searched `components/layout/` - nothing exists?
- [ ] Searched feature directories - no similar pattern?
- [ ] Checked if BaseDrawer can be used for side panels?
- [ ] Checked if CpTable can be used for tables?
- [ ] Checked if existing chips can be styled differently?
- [ ] Verified the component is truly unique to this use case?

**If ANY existing component is close:**
1. Propose extending the existing component
2. Add props to make it more flexible
3. Document the extension in component file

**❌ INSTANT REJECT**:
- New table component (use CpTable)
- New drawer component (use BaseDrawer)
- New chip variant (extend chipStyles.ts)
- New loading spinner (use LoadingSpinner)
- New modal (use ConfirmationDialog or DetailModal)

---

## Redux Slice Creation Checklist

**Before creating a NEW slice:**

- [ ] Examined all slices in `slices/` directory?
- [ ] Confirmed similar entity doesn't exist?
- [ ] Reviewed state structure pattern?
- [ ] Committed to following `RequestState` enum?
- [ ] Committed to `data: Entity[]` pattern?

**MANDATORY**:
- Use `RequestState` enum for all async operation states
- Use `error?: string | Error` for error handling
- Simple array for `data`, not normalized objects
- Consistent naming: `fetch*Status`, not `*Loading`

---

## TypeScript Patterns

### Component Props

**MANDATORY PATTERN**:

```typescript
interface ComponentNameProps {
  // Required props
  entity: EntityType;
  onAction: (entity: EntityType) => void;
  
  // Optional props with defaults
  loading?: boolean;
  testId?: string;
  
  // Optional callback props use optional chaining
  onEdit?: (entity: EntityType) => void;
}

export const ComponentName: FC<ComponentNameProps> = ({
  entity,
  onAction,
  loading = false,
  testId = 'component-name',
  onEdit,
}) => {
  const handleEdit = useCallback(() => {
    onEdit?.(entity); // Optional chaining
  }, [entity, onEdit]);
  
  // ...
};
```

### API Response Types

**MANDATORY PATTERN** - Define response types:

```typescript
export interface EntityResponse {
  result: {
    items: Entity[];
    total?: number;
  };
}

// Use in API calls
const response = await service.get<EntityResponse>('/entities');
return response.data.result.items;
```

---

## Anti-Patterns - INSTANT REJECTION

### ❌ Component Anti-Patterns

**REJECT**:
```typescript
// Custom table when CpTable exists
const MyCustomTable = () => { /* ... */ };

// Custom drawer when BaseDrawer exists
const MySidePanel = () => { /* ... */ };

// New chip color without using chipStyles
const MyChip = styled(Chip)({ color: '#FF0000' });

// Anonymous functions in render
<Button onClick={() => handleClick(item)} /> // Create stable reference!
```

### ❌ Redux Anti-Patterns

**REJECT**:
```typescript
// Wrong state structure
interface BadState {
  entities: { [id: string]: Entity };  // Normalized
  loading: boolean;                     // Not RequestState
  error: string | null;                 // Not union type
}

// Wrong action pattern
export const fetchEntities = () => {
  // Missing try-catch, error handling
  const data = await API.get();
  dispatch(setEntities(data));
};

// Mixing patterns
const slice = createSlice({
  // Uses manual actions AND createAsyncThunk - WRONG
});
```

### ❌ Hook Anti-Patterns

**REJECT**:
```typescript
// Using plain hooks instead of typed versions
import { useDispatch, useSelector } from 'react-redux';

// Not checking initialization state
useEffect(() => {
  dispatch(fetch()); // Always fetches, no state check
}, []);

// Inconsistent return object
return { data, isLoading }; // Missing error, fetchStatus
```

### ❌ Styling Anti-Patterns

**REJECT**:
```typescript
// Hardcoded colors
<Box sx={{ color: '#F7CA79' }} />

// Hardcoded spacing
<Box sx={{ padding: '16px' }} />

// Not using responsive breakpoints
<Box sx={{ width: '50%' }} /> // Should use { xs: '100%', md: '50%' }

// Inline styles instead of styled components
<div style={{ backgroundColor: 'blue' }} />
```

---

## Service & API Patterns

### Service Pattern

**MANDATORY** - Use existing service instances:

```typescript
import { bffService } from '../services/bffService';
import { investorService } from '../services/investorService';

// ❌ DO NOT create new axios instances
// ❌ DO NOT create new service files without checking existing
```

### API Call Pattern

**MANDATORY**:

```typescript
// In API file (api/entityAPI.ts)
import { investorService } from '../services/investorService';

export const getEntities = async (): Promise<Entity[]> => {
  const response = await investorService.get<EntityResponse>(
    '/service-entity/entities'
  );
  
  if (response.status !== 200) {
    throw new Error('Failed to fetch entities');
  }
  
  return response.data.result.items;
};
```

---

## Enforcement Guidelines

### When to Create New Components

**ONLY create new components when:**
1. No existing component provides similar functionality
2. The component represents a completely unique UI pattern
3. Extending an existing component would make it overly complex (>300 lines)
4. You have explicit approval from tech lead after demonstrating research

### When to Extend Existing Components

**Extend instead of creating when:**
1. Existing component does 80%+ of what you need
2. Adding props would make it more flexible for future use
3. The core structure/behavior is the same
4. You can maintain backward compatibility

### Pattern Deviation Process

If you believe a pattern should be deviated from:

1. Document why existing pattern doesn't fit
2. Show research of existing components/patterns
3. Propose minimal changes to existing pattern
4. Get explicit approval before implementing
5. Update this document with the new pattern

---

## Quick Reference

### Must-Use Components
- **Tables**: CpTable + PaginatedTableWrapper
- **Drawers**: BaseDrawer
- **Modals**: ConfirmationDialog, DetailModal
- **Loading**: LoadingSpinner, SkeletonCell
- **Status**: Status Chips (chipStyles.ts)
- **Layout**: AppLayout, Header, NavigationDrawer
- **Empty States**: NoResultsBox

### Must-Use Patterns
- **Redux**: `RequestState` enum, `data: Entity[]`, typed hooks
- **Hooks**: `useAppDispatch`, `useAppSelector`
- **Styling**: Theme tokens, SX prop, slot-based styled components
- **Types**: Explicit interfaces, no `any`, union error types

### Files to Check First
- `components/common/` - Reusable UI components
- `components/layout/` - Layout components
- `slices/` - Redux patterns
- `hooks/` - Custom hooks
- `services/` - API services

---

## Related Rules

- [Design System Rules](mdc:.cursor/rules/design_system_rules.mdc) - MUI styling details
- [Expert Frontend Developer](mdc:.cursor/rules/personas/expert-frontend-developer.mdc) - Development patterns
- [Expert Frontend Code Reviewer](mdc:.cursor/rules/personas/expert-frontend-code-reviewer.mdc) - Review standards
- [Clean Code Standards](mdc:.cursor/rules/clean-code.mdc) - General code quality

---

**Remember**: Every line of duplicate code is technical debt. Every new pattern without justification is a maintenance burden. When in doubt, REUSE.
