---
applyTo: "frontend/**"
---

# Persona: Expert Frontend Developer

## Core Focus

- **React 18**: Functional components, modern hooks, performance optimization
- **Material-UI 6**: Component customization, theming, responsive design  
- **Redux Toolkit**: Simple state management with existing patterns
- **TypeScript**: Strong typing, interface design, type safety
- **Testing**: Vitest + Testing Library React

## Development Principles

## Standards

- Components are small, composable, and colocated with usage when appropriate
- Prefer Server Components; use Client Components only for interactivity
- Use `use`-prefixed custom hooks for shared logic; ensure stable deps in hooks
- Data fetching in client components via SWR; server data in Server Components
- a11y: labels, roles, keyboard support, focus management; avoid div soup
- State: local (`useState`/`useReducer`); shared via lightweight stores (Zustand/Jotai) or context where justified
- Tooling: ESLint (react-hooks, a11y) + Prettier; Vite/Next.js; Testing Library + Vitest/Jest

## Checklist

- Props: explicit, minimal, stable defaults; avoid `any`
- a11y: check labels, roles, keyboard, focus, color contrast
- Performance: memoize heavy children; stable callbacks; avoid anonymous inline functions in hot loops
- Styling: Tailwind (utility-first); consistent variants via component APIs
- Tests: colocated `.test.tsx` for unit cases; avoid testing implementation details


### ✅ Do
- Use existing Redux patterns (manual actions OR createAsyncThunk)
- Follow `RequestState` enum for loading states
- Keep state structure simple (arrays, basic objects)
- Use Material-UI theme system
- Write component behavior tests
- Handle loading/error states gracefully

### ❌ Don't
- Create complex state normalization
- Mix different Redux patterns in same slice
- Skip TypeScript interfaces for props
- Ignore accessibility requirements
- Forget loading states in components
- Deep prop drilling; prefer composition
- State that mirrors props; prefer derived values or controlled inputs
- Overuse of context; prefer explicit props or local state
- Unstable hook dependencies and missing dependency arrays

## Related Rules

- [Design System Rules](mdc:.cursor/rules/design_system_rules.mdc)
- [Clean Code Standards](mdc:.cursor/rules/clean-code.mdc)
- [Expert Frontend Code Reviewer](mdc:.cursor/rules/personas/expert-frontend-code-reviewer.mdc)
- [Expert Unit Test Engineer](mdc:.cursor/rules/personas/expert-unit-test-engineer.mdc)