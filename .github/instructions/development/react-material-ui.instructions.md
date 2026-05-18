---
applyTo: "frontend/**/*.tsx,frontend/**/*.ts"
---

# React + Material-UI Patterns

Component development patterns using React 18, TypeScript 5, and Material-UI 6.

## Core Stack

- **React 18.2** - Functional components with hooks
- **TypeScript 5.8** - Strict mode enabled
- **Material-UI 6.2** - `@mui/material`, `@mui/icons-material`, `@mui/x-data-grid`
- **Redux Toolkit** - State management integration

## Component Structure

```tsx
import { Box, Typography, useTheme } from '@mui/material';
import { useAppSelector, useAppDispatch } from '../../hooks/reduxHooks';

interface InvestorCardProps {
  investor: Investor;
  onEdit?: (investor: Investor) => void;
  variant?: 'compact' | 'detailed';
}

export const InvestorCard = ({ investor, onEdit, variant = 'compact' }: InvestorCardProps) => {
  const theme = useTheme();
  const dispatch = useAppDispatch();
  
  return (
    <Box sx={{ 
      p: 2, 
      border: 1, 
      borderColor: 'divider', 
      borderRadius: 1 
    }}>
      <Typography variant="h6">{investor.name}</Typography>
      {variant === 'detailed' && (
        <Typography 
          variant="body2" 
          sx={{ color: theme.palette.text.secondary }}
        >
          {investor.description}
        </Typography>
      )}
    </Box>
  );
};
```

## Styling Patterns

### Theme Integration
```tsx
const theme = useTheme();

// Use theme tokens for consistency
<Typography sx={{
  color: theme.palette.text.primary,
  fontSize: '16px',
  fontWeight: 400,
  lineHeight: '24px',
  letterSpacing: '0.15px',
}}>
```

### Responsive Design
```tsx
<Box sx={{
  display: { xs: 'block', md: 'flex' },
  gap: theme.spacing(2),
  p: { xs: 1, sm: 2, md: 3 },
}}>
```

### Component Variants
```tsx
<Button 
  variant="contained"
  size="small"
  sx={{ mt: theme.spacing(2) }}
>
  Save
</Button>
```

## Data Grid Usage

```tsx
import { DataGrid, GridColDef } from '@mui/x-data-grid';

const columns: GridColDef[] = [
  { field: 'investorId', headerName: 'ID', width: 90 },
  { field: 'name', headerName: 'Investor Name', width: 200 },
  { field: 'status', headerName: 'Status', width: 130 },
];

<DataGrid
  rows={investors}
  columns={columns}
  pagination
  pageSizeOptions={[5, 10, 25]}
  checkboxSelection
  disableRowSelectionOnClick
/>
```

## Form Integration

Use existing `useState` pattern with Material-UI:

```tsx
import { TextField, FormControl, InputLabel, Select, MenuItem } from '@mui/material';

const [formData, setFormData] = useState({ name: '', type: 'individual' });
const [errors, setErrors] = useState<Record<string, string>>({});

<TextField
  fullWidth
  size="small"
  label="Investor Name"
  value={formData.name}
  onChange={(e) => setFormData(prev => ({ ...prev, name: e.target.value }))}
  error={!!errors.name}
  helperText={errors.name}
  sx={{ mb: 2 }}
/>

<FormControl fullWidth size="small">
  <InputLabel>Type</InputLabel>
  <Select
    value={formData.type}
    label="Type"
    onChange={(e) => setFormData(prev => ({ ...prev, type: e.target.value }))}
  >
    <MenuItem value="individual">Individual</MenuItem>
    <MenuItem value="institutional">Institutional</MenuItem>
  </Select>
</FormControl>
```

## Layout Components

```tsx
import { Paper, Divider, Stack } from '@mui/material';

<Paper sx={{ p: 3 }}>
  <Typography variant="h5" gutterBottom>
    Investor Management
  </Typography>
  <Divider sx={{ mb: 2 }} />
  
  <Stack spacing={2}>
    <InvestorFilter />
    <InvestorList />
  </Stack>
</Paper>
```

## Icon Usage

```tsx
import { Edit, Delete, Add } from '@mui/icons-material';
import { IconButton, Fab } from '@mui/material';

<IconButton onClick={handleEdit} size="small">
  <Edit fontSize="small" />
</IconButton>

<Fab 
  color="primary" 
  sx={{ position: 'fixed', bottom: 16, right: 16 }}
  onClick={handleAdd}
>
  <Add />
</Fab>
```

## Redux Integration

```tsx
import { useAppSelector, useAppDispatch } from '../../hooks/reduxHooks';

const InvestorList = () => {
  const investors = useAppSelector(selectInvestors);
  const loading = useAppSelector(selectInvestorsLoading);
  const dispatch = useAppDispatch();
  
  useEffect(() => {
    dispatch(fetchInvestorsAction());
  }, [dispatch]);
  
  if (loading) return <CircularProgress />;
  
  return (
    <List>
      {investors.map(investor => (
        <InvestorListItem key={investor.investorId} investor={investor} />
      ))}
    </List>
  );
};
```

## Component Organization

```
features/[feature-name]/
├── components/
│   └── [ComponentName]/
│       ├── [ComponentName].tsx
│       └── [ComponentName].spec.tsx
└── pages/
```

## Testing with Material-UI

```tsx
import { render, screen } from '@testing-library/react';
import { ThemeProvider } from '@mui/material/styles';
import { createTheme } from '@mui/material/styles';

const theme = createTheme();

test('renders investor card', () => {
  render(
    <ThemeProvider theme={theme}>
      <InvestorCard investor={mockInvestor} />
    </ThemeProvider>
  );
  
  expect(screen.getByText('Test Investor')).toBeInTheDocument();
});
```

## Key Patterns

### ✅ Material-UI Best Practices
- Use `useTheme()` for theme token access
- Use `sx` prop for component-specific styling
- Leverage theme spacing: `theme.spacing(2)`
- Use responsive breakpoints: `{ xs: 'block', md: 'flex' }`
- Use `size="small"` consistently for forms
- Follow established variant patterns

### ❌ Avoid
- Inline styles without theme tokens
- Hard-coded spacing values
- Missing TypeScript interfaces for props
- Forgetting to handle loading states
- Skipping responsive design considerations

## Shared Components

**Use from `components/common/`:**
- `LoadingSpinner`, `ErrorBoundary`
- `DataTable`, `SearchInput`
- `UserAvatar`, `Comments`

**Use from `components/layout/`:**
- `Header`, `NavigationDrawer`
- `EnvironmentBanner`, `SystemDownBanner`

## Related Rules

- [Form Handling](mdc:.cursor/rules/frontend/form-handling.mdc)
- [Redux Patterns](mdc:.cursor/rules/frontend/redux-patterns.mdc)
- [Testing Patterns](mdc:.cursor/rules/frontend/testing-patterns.mdc)