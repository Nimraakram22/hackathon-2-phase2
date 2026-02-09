---
name: frontend
description: Develop, refactor, and debug Next.js (latest) React applications with TypeScript 5 strict mode. Use when creating pages, components, or working with frontend code. Covers App Router, React Query, Zustand, Tailwind CSS 4, GSAP animations, and Better Auth integration.
---

# Frontend Development Skill

Develop and maintain the Next.js (latest) frontend application following project conventions and best practices.

## Project Structure

The frontend uses a feature-based architecture in `frontend/`:

```
frontend/
├── app/                    # Next.js App Router pages
│   ├── (homepage)/         # Route groups
│   ├── api/                # API routes
│   ├── auth/               # Auth pages (sign-in, sign-up)
│   ├── dashboard/          # Protected routes
│   └── layout.tsx          # Root layout
├── Components/             # Reusable UI components (PascalCase)
├── features/               # Feature-specific components
├── lib/                    # Utilities and libraries
│   ├── api/                # API clients + React Query hooks
│   ├── auth-client.ts      # Better Auth client hooks
│   ├── hooks/              # Custom hooks
│   ├── stores/             # Zustand stores
│   ├── types/              # TypeScript definitions
│   └── gsap/               # Animation utilities
├── hooks/                  # Root-level custom hooks
├── styles/                 # CSS design tokens
└── middleware.ts           # Route protection
```

## Conventions

### Component Organization

**Component Organization:**
- **Components/**: Reusable, presentational UI components with CSS Modules for scoped styling
  - Each component has its own folder with `ComponentName.tsx` and `componentName.module.css`
  - Barrel export (`index.ts`) at the Components root for clean imports
  - Example: `import { Header, Footer } from '@/Components'`

- **features/**: Feature-specific page components (containers/orchestration)
  - Each feature has its own folder with `FeatureName.tsx` and `featureName.module.css`
  - Features orchestrate Components and manage feature-specific state
  - Only make the component "use client" i.e. client rendered when there is not choice, else use **server componenets** to enhance the performance.
  - Barrel export (`index.ts`) at the features root
  - Example: `import { HomePage } from '@/features'`

- **app/**: Next.js App Router pages
  - `page.tsx` files are **server components** by default
  - Pages act as thin wrappers that render feature components from `@/features`
  - Route groups `(group-name)` for organization without affecting URL structure
  - Global layout in `layout.tsx` handles Header and Footer

**CSS Modules Convention:**
- Use CSS Modules for scoped styling: `componentName.module.css`
- Import styles as: `import styles from "./componentName.module.css"`
- Access styles as: `className={styles['class-name']}` (kebab-case class names)
- Avoid global styles unless in `globals.css`

**Import Path Aliases:**
- `@/Components` → Components directory
- `@/features` → Features directory
- Maintain barrel exports (`index.ts`) for clean imports
### Naming Conventions

- **Components**: PascalCase (e.g., `TaskCard`, `Header`)
- **Files**: camelCase for utilities, PascalCase for components
- **Directories**: PascalCase for component folders, camelCase for utilities
- **Types**: PascalCase with descriptive names (e.g., `Task`, `UserSession`)

### Imports

```typescript
// Components
import { Header } from '@/Components/Header'

// Feature components
import { DashboardContent } from '@/features/Dashboard'

// API + hooks
import { useTasks } from '@/lib/hooks'
import { tasksApi } from '@/lib/api/tasks'

// Types
import type { Task, User } from '@/lib/types'
```

## Best Practices

### Server vs Client Components

- **Default to Server Components** (no `'use client'`) for performance
- Add `'use client'` only when you need:
  - React hooks (`useState`, `useEffect`, `useCallback`)
  - Event handlers (`onClick`, `onSubmit`)
  - Client-side interactivity

### Data Fetching Pattern

Use React Query for server state:

```typescript
// lib/api/tasks.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'

export function useTasks(projectId?: string) {
  return useQuery({
    queryKey: ['tasks', projectId],
    queryFn: () => tasksApi.getAll(projectId),
    staleTime: 60 * 1000, // 60 seconds
  })
}

export function useCreateTask() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: tasksApi.create,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['tasks'] })
    },
  })
}
```

Always include proper error handling and loading states.

### State Management

- **UI State** (filters, sorting, modals): Zustand in `lib/stores/uiStore.ts`
- **Server State**: React Query
- **Component State**: `useState` / `useReducer`

### Type Safety

- Use TypeScript 5 strict mode - **no `any` types**
- Define shared types in `lib/types/`
- Use Zod for runtime validation (`lib/types/schemas.ts`)
- Match frontend types to backend Pydantic models

### API Integration

- Base URL: `NEXT_PUBLIC_API_URL` (default: `http://localhost:8000/api/v1`)
- Attach JWT token from Better Auth to headers
- Handle auth errors and redirect to sign-in on 401

```typescript
const getAuthHeader = () => {
  const token = getJwtToken()
  return token ? { Authorization: `Bearer ${token}` } : {}
}
```

### Styling

- **Tailwind CSS 4** for utility-first styling
- Design tokens in `styles/design-tokens.css`
- CSS Modules for component-specific styles
- Follow existing color/spacing tokens from design tokens

### Animations

- **GSAP** for complex animations (`lib/gsap/`)
- **Framer Motion** for simpler transitions
- Always respect `prefers-reduced-motion` (use `useReducedMotion` hook)

### Authentication

- Client: Use `useSession()`, `signIn()`, `signOut()` from `lib/auth-client.ts`
- Server: Use Better Auth server utilities from `lib/api/auth.ts`
- Protect routes via `middleware.ts`

## Creating New Features

1. **Define types** in `lib/types/` (match backend schema)
2. **Create API functions** in `lib/api/` with React Query hooks
3. **Build UI components** in `Components/` (generic) or `features/` (specific)
4. **Add Zustand state** in `lib/stores/` if needed
5. **Create page** in `app/` with proper layout wrapper
6. **Add animations** via GSAP/Motion if applicable
7. **Test** the feature works with real API data

## Common Tasks

### Adding a New Page

```typescript
// app/new-page/page.tsx
import { PageLayout } from '@/Components/Layout' // or use existing layout

export default function NewPage() {
  return (
    <PageLayout>
      <h1>Page Title</h1>
      {/* content */}
    </PageLayout>
  )
}
```

### Adding a Component

```typescript
// Components/NewComponent/NewComponent.tsx
'use client'

import { useState } from 'react'
import styles from './newComponent.module.css'

interface NewComponentProps {
  title: string
  onAction: (value: string) => void
}

export function NewComponent({ title, onAction }: NewComponentProps) {
  const [value, setValue] = useState('')

  return (
    <div className={styles.container}>
      <h2>{title}</h2>
      <input
        value={value}
        onChange={(e) => setValue(e.target.value)}
        className="tailwind-class"
      />
      <button onClick={() => onAction(value)}>Submit</button>
    </div>
  )
}
```

### Adding API Integration

```typescript
// lib/api/new-feature.ts
import { apiClient } from './client'
import type { NewFeature, NewFeatureInput } from '@/lib/types'

export const newFeatureApi = {
  getAll: async (): Promise<NewFeature[]> => {
    const response = await apiClient.get('/new-feature')
    return response.data.items
  },

  create: async (data: NewFeatureInput): Promise<NewFeature> => {
    const response = await apiClient.post('/new-feature', data)
    return response.data
  },
}
```

### Using Zustand for UI State

```typescript
// lib/stores/newStore.ts
import { create } from 'zustand'

interface NewStore {
  isOpen: boolean
  filter: string
  setIsOpen: (open: boolean) => void
  setFilter: (filter: string) => void
}

export const useNewStore = create<NewStore>((set) => ({
  isOpen: false,
  filter: '',
  setIsOpen: (open) => set({ isOpen: open }),
  setFilter: (filter) => set({ filter }),
}))
```

## Accessibility

- Use semantic HTML (`nav`, `main`, `article`, etc.)
- Add ARIA labels where needed
- Support keyboard navigation
- Respect `prefers-reduced-motion`
- Use proper heading hierarchy (h1 → h2 → h3)

## Performance

- Use React Query's `staleTime` to prevent over-fetching
- Implement virtual lists for large datasets (TanStack Virtual)
- Optimize images with Next.js `<Image />`
- Lazy load non-critical components

## Testing

- Write tests for critical component logic
- Test API integrations with MSW or integration tests
- Verify error states and loading states

## Troubleshooting

### Auth Issues (401)
- Check JWT token is attached to requests
- Verify session is valid with `useSession()`
- Redirect to `/auth/sign-in` on auth failure

### Type Errors
- Run `npm run lint` to catch TypeScript issues
- Ensure types match backend Pydantic models
- Use `satisfies` operator for type narrowing

### Build Issues
- Clear `.next` cache: `rm -rf .next`
- Reinstall deps: `npm install`
- Check `tsconfig.json` path aliases
