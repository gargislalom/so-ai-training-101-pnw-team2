---
applyTo: "frontend/**"
---

# Portal Loan Servicing Design System Rules

## Design System Structure

### 1. Token Definitions

#### Color Palette
Design tokens are centrally defined in `frontend/src/providers/MuiProvider.tsx`:

```typescript
// Primary Colors - Golden/Yellow tones
primary: {
  main: mode === 'light' ? '#F7CA79' : '#E7A563',
  light: mode === 'light' ? '#FFDC9C' : '#FFBE7B',
  dark: mode === 'light' ? '#FFC968' : '#C17D36',
  contrastText: '#FFFFFF',
}

// Secondary Colors - Red tones
secondary: {
  main: mode === 'light' ? '#A1272A' : '#D03232',
  light: mode === 'light' ? '#D03E42' : '#E44646',
  dark: mode === 'light' ? '#85191C' : '#C12929',
  contrastText: '#FFFFFF',
}

// Tertiary Colors
tertiary: {
  blueGray: '#B5C4D7',
  teal: '#12535A',
  darkBlueGray: '#7A8698',
  lightBlueGray: '#B6C3D6',
  lightGreen: '#A0D4D1',
  softPink: '#F3B3AF',
}

// Status Colors
error: { main: '#E53935' | '#EB3F00' }
warning: { main: '#E9D501' | '#F8E513' }
info: { main: '#0277BD' | '#29B6F6' }
success: { main: '#2E7D32' | '#66BB6A' }
caution: { main: '#FFA000' | '#C44B00' }
```

#### Typography Scale
```typescript
typography: {
  fontFamily: '"Sofia Sans", "Sofia Sans Extra Condensed"',
  h1: { fontSize: '96px', fontWeight: 300, lineHeight: '112.03px', letterSpacing: '-1.5px' },
  h2: { fontSize: '60px', fontWeight: 300, lineHeight: '72px', letterSpacing: '-0.5px' },
  h3: { fontSize: '48px', fontWeight: 400, lineHeight: '56.02px', letterSpacing: '0px' },
  h4: { fontSize: '34px', fontWeight: 400, lineHeight: '41.99px', letterSpacing: '0.25px' },
  h5: { fontSize: '28px', fontWeight: 400, lineHeight: '37.35px', letterSpacing: '0px' },
  h6: { fontSize: '24px', fontWeight: 400, lineHeight: '32.02px', letterSpacing: '0.15px' },
  h7: { fontSize: '20px', fontWeight: 500, lineHeight: '32px', letterSpacing: '0.15px' },
  subtitle1: { fontSize: '16px', fontWeight: 400, lineHeight: '28px' },
  subtitle2: { fontSize: '14px', fontWeight: 500, lineHeight: '21.98px' },
  body1: { fontSize: '16px', fontWeight: 400, lineHeight: '24px' },
  body2: { fontSize: '14px', fontWeight: 400, lineHeight: '20px' },
}
```

#### Spacing System
- Base unit: 8px (MUI default)
- Common spacings: 8px, 16px, 24px, 32px, 40px, 48px, 56px, 64px

#### Breakpoints
```typescript
breakpoints: {
  xs: 0,      // Mobile
  sm: 1024,   // Tablet
  md: 1280,   // Small Desktop
  lg: 1600,   // Desktop
  xl: 1920,   // Large Desktop
}
```

### 2. Component Library

#### Component Architecture
- **Location**: `frontend/src/components/`
- **Structure**:
  - `common/` - Reusable UI components
  - `layout/` - Page layout components
  - `features/` - Feature-specific components

#### Key Component Patterns

##### Styled Components Pattern
```typescript
// Use MUI styled with slot-based naming
const ComponentRoot = styled(Box, {
  name: 'ComponentName',
  slot: 'Root',
})({});

const ComponentElement = styled(Element, {
  name: 'ComponentName',
  slot: 'ElementName',
})({});
```

##### Chip Components
- Location: `frontend/src/components/common/Chips/`
- Status chips: Active, Added, Dropped, Hold, Status, Undrop, Activate
- Shared styles in `chipStyles.ts`

##### Table Components
- CpTable: Main table component with sticky columns, sorting, pagination
- PaginatedTableWrapper: Wrapper for tables with pagination controls
- Custom variants: 'default', 'loan', 'loanDetail'

##### Form Components
- LoanDataField: Editable field with violation handling
- BaseDrawer: Side panel with consistent structure
- ConfirmationDialog: Standard confirmation modal

### 3. Frameworks & Libraries

- **UI Framework**: React 18.2.0
- **State Management**: Redux Toolkit 1.9.1
- **Component Library**: Material-UI (MUI) v6.2.1
- **Data Grid**: @mui/x-data-grid 8.8.0
- **Date Pickers**: @mui/x-date-pickers 7.26.0
- **Routing**: React Router DOM 6.4.3
- **Forms**: React Hook Form 7.56.3
- **Styling**: @emotion/react & @emotion/styled
- **Charts**: Recharts 2.15.3
- **Build System**: Vite 6.3.5
- **Type System**: TypeScript 5.8.3

### 4. Asset Management

#### Asset Storage
```
frontend/src/assets/
├── corporateLogomark/    # Corporate logomarks
├── corporateLogos/       # Corporate logos
├── platformLogo/         # Platform-specific logos
├── SNap/                 # Mascot SVGs
└── strapline/            # Strapline images
```

#### Asset Import Pattern
```typescript
// Import images at top of file
import snLogo from '../../../assets/platformLogo/snsc-platform-logo-1.png';
import ohSNap from '../../../assets/SNap/Oh_SNap.svg';

// Use in JSX
<img src={snLogo} alt="Logo" />
```

### 5. Icon System

#### Icon Libraries
- **Primary**: @mui/icons-material 6.2.1
- **Secondary**: react-icons 4.7.1

#### Icon Usage Pattern
```typescript
// Import specific icons
import HomeIcon from '@mui/icons-material/Home';
import { QuestionAnswer } from '@mui/icons-material';
import SearchIcon from '@mui/icons-material/Search';

// Use in components
<IconButton>
  <SearchIcon />
</IconButton>
```

#### Common Icons
- Navigation: Home, HolidayVillageRounded, AccountBalance
- Actions: Search, Clear, Close, Edit, Delete, Add
- Status: Error, Warning, Info, Success
- User: Person, AccountCircle, SupervisedUserCircle

### 6. Styling Approach

#### CSS Methodology
- **Primary**: CSS-in-JS using @emotion/styled
- **Theme Integration**: MUI's theme provider system
- **Component Styles**: Styled components with slot-based architecture

#### Styling Patterns

##### Component Styling
```typescript
// Styled component with theme access
const StyledComponent = styled(MuiComponent)(({ theme }) => ({
  backgroundColor: theme.palette.background.paper,
  padding: theme.spacing(2),
  [theme.breakpoints.down('sm')]: {
    padding: theme.spacing(1),
  },
}));
```

##### SX Prop Usage
```typescript
// Inline styles using sx prop
<Box sx={{
  display: 'flex',
  gap: 2,
  p: { xs: 2, sm: 3 },
  bgcolor: 'background.default'
}} />
```

##### Global Styles
- Defined in MuiProvider via CssBaseline
- Theme-aware dark/light mode switching

#### Responsive Design
```typescript
// Breakpoint-based responsive values
sx={{
  width: { xs: '100%', sm: '50%', md: '33%' },
  padding: { xs: 1, sm: 2, md: 3 },
  display: { xs: 'none', sm: 'block' }
}}
```

### 7. Project Structure

```
frontend/src/
├── api/               # API service modules
├── assets/           # Images, icons, static files
├── components/       # Reusable components
│   ├── common/      # Shared UI components
│   └── layout/      # Layout components
├── features/        # Feature-based modules
│   └── [feature]/
│       ├── components/
│       ├── pages/
│       └── hooks/
├── hooks/           # Custom React hooks
├── models/          # TypeScript type definitions
├── providers/       # Context providers (MUI, Auth)
├── router/          # Routing configuration
├── services/        # Business logic services
├── slices/          # Redux slices
├── store/           # Redux store configuration
├── types/           # Global type definitions
├── utils/           # Utility functions
└── workers/         # Web workers

```

## Design System Implementation Guidelines

### Creating New Components

1. **Location**: Place in appropriate directory
   - Shared: `components/common/`
   - Feature-specific: `features/[feature]/components/`
   - Layout: `components/layout/`

2. **File Structure**:
```
ComponentName/
├── ComponentName.tsx       # Component implementation
├── ComponentName.spec.tsx  # Tests
├── ComponentName.styles.ts # Styles (if complex)
└── index.ts               # Export barrel
```

3. **Component Template**:
```typescript
import { FC } from 'react';
import { Box, styled } from '@mui/material';

interface ComponentNameProps {
  // Props definition
  testId?: string;
}

const ComponentNameRoot = styled(Box, {
  name: 'ComponentName',
  slot: 'Root',
})(({ theme }) => ({
  // Styles
}));

export const ComponentName: FC<ComponentNameProps> = ({
  testId = 'component-name',
  ...props
}) => {
  return (
    <ComponentNameRoot data-testid={testId}>
      {/* Component content */}
    </ComponentNameRoot>
  );
};
```

### Theming Guidelines

1. **Always use theme values** for colors, spacing, typography
2. **Support dark mode** by using theme-aware colors
3. **Use semantic color names** (primary, secondary, error) not hex values
4. **Leverage MUI's palette** for consistency

### Responsive Design Rules

1. **Mobile-first approach**: Design for mobile, enhance for desktop
2. **Use breakpoint system**: xs, sm, md, lg, xl
3. **Test all breakpoints**: Ensure layout works at all sizes
4. **Hide/show elements**: Use display utilities for responsive visibility

### State Management Patterns

1. **Redux for global state**: User data, app settings, shared data
2. **Local state for UI**: Form inputs, toggles, temporary states
3. **Custom hooks**: Encapsulate complex logic
4. **Context for themes**: Color mode, locale settings

### Form Patterns

1. **Use React Hook Form** for complex forms
2. **MUI form components** for consistency
3. **Validation feedback**: Show errors clearly
4. **Loading states**: Indicate submission progress
5. **Success feedback**: Confirm successful actions

### Table Patterns

1. **Use CpTable component** for data tables
2. **Implement sorting** where applicable
3. **Add pagination** for large datasets
4. **Sticky columns** for important data
5. **Row actions**: Edit, delete, view details

### Navigation Patterns

1. **Drawer navigation**: Collapsible side navigation
2. **Breadcrumbs**: Show location hierarchy
3. **Search bar**: Global search in header
4. **Tab navigation**: For related content sections

### Loading & Error States

1. **Loading spinners**: Use consistent LoadingSpinner component
2. **Skeleton screens**: For content placeholders
3. **Error boundaries**: Catch and display errors gracefully
4. **Empty states**: Clear messaging when no data
5. **System down banner**: For maintenance/outages

### Accessibility Requirements

1. **ARIA labels**: Add to interactive elements
2. **Keyboard navigation**: Ensure all actions keyboard accessible
3. **Focus management**: Logical tab order
4. **Color contrast**: Meet WCAG AA standards
5. **Screen reader support**: Test with screen readers

### Testing Standards

1. **Unit tests**: For utilities and hooks
2. **Component tests**: Using React Testing Library
3. **E2E tests**: Using Playwright
4. **Test IDs**: Add data-testid attributes
5. **Coverage targets**: Maintain 80%+ coverage

## Figma Integration Notes

### Figma File Reference
- **Main Design File**: <PRODUCT_NAME>-Wireframes
- **File Key**: TZH1XyeXGdLjhke4KgiIP5
- **Common Node IDs**: Referenced in planning documents

### Design Tokens Sync
When syncing from Figma:
1. Colors should map to theme palette
2. Typography should use Sofia Sans font family
3. Spacing should align with 8px grid
4. Component states should match MUI patterns

### Component Mapping
- Figma `<TextField>` → MUI TextField
- Figma `<Paper>` → MUI Paper
- Figma `<Button>` → MUI Button variants
- Figma icons → @mui/icons-material

### Workflow Integration
1. Review Figma designs for new features
2. Extract design tokens and measurements
3. Implement using existing component patterns
4. Maintain consistency with design system
5. Document any deviations or additions

## Best Practices

### Performance
1. **Lazy load** feature modules
2. **Memoize** expensive computations
3. **Virtualize** long lists
4. **Optimize** images and assets
5. **Code split** by route

### Code Quality
1. **TypeScript** for type safety
2. **ESLint** for code standards
3. **Prettier** for formatting
4. **Consistent naming** conventions
5. **Clear documentation** in code

### Collaboration
1. **Follow patterns** established in codebase
2. **Review existing** components before creating new
3. **Update documentation** when adding features
4. **Communicate changes** to team
5. **Maintain consistency** across features

## Dark Mode Considerations

1. **Color adaptation**: All colors have light/dark variants
2. **Contrast ratios**: Ensure readability in both modes
3. **Background surfaces**: Use theme.palette.background
4. **Text colors**: Use theme.palette.text
5. **Component states**: Test hover/focus in both modes

## Data Visualization

1. **Recharts library**: For charts and graphs
2. **Theme colors**: Use palette colors in charts
3. **Responsive charts**: Adapt to container size
4. **Accessibility**: Provide data tables as alternatives
5. **Loading states**: Show while data loads

## File Upload Patterns

1. **Dropzone component**: For drag-and-drop
2. **Progress indicators**: Show upload progress
3. **File validation**: Check type and size
4. **Error handling**: Clear error messages
5. **Success feedback**: Confirm successful uploads