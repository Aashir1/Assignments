# Project Structure Patterns

Detailed organization patterns for Next.js applications of different sizes.

## Table of Contents

1. [Analyzing Existing Projects](#analyzing-existing-projects)
2. [Small Projects](#small-projects)
3. [Medium Projects](#medium-projects)
4. [Large Projects](#large-projects)
5. [Feature Module Pattern](#feature-module-pattern)
6. [Common Conventions](#common-conventions)

---

## Analyzing Existing Projects

Before adding code to an existing project, understand its structure.

### Exploration Checklist

```bash
# 1. Understand the entry point
ls src/app/          # App Router structure
ls src/pages/        # Pages Router (if present)

# 2. Find component organization
ls src/components/   # Shared components
ls src/features/     # Feature modules
ls src/ui/           # UI primitives

# 3. Identify styling approach
grep -r "tailwind" package.json           # Tailwind
ls src/**/*.module.css                    # CSS Modules
grep -r "styled-components" package.json  # Styled Components

# 4. Check for state management
grep -r "zustand\|redux\|jotai" package.json

# 5. Find API/data patterns
ls src/lib/          # Utilities
ls src/services/     # API services
ls src/hooks/        # Custom hooks
```

### Key Questions to Answer

1. **Component Pattern**: Flat files or folder-per-component?
   ```
   // Flat
   components/Button.tsx
   components/Card.tsx

   // Folder
   components/Button/index.tsx
   components/Button/Button.module.css
   ```

2. **Import Aliases**: What paths are configured?
   ```json
   // tsconfig.json
   {
     "paths": {
       "@/*": ["./src/*"],
       "~/*": ["./*"]
     }
   }
   ```

3. **Barrel Exports**: Does the project use index.ts re-exports?
   ```ts
   // components/index.ts
   export { Button } from './Button'
   export { Card } from './Card'
   ```

4. **File Naming**: kebab-case, PascalCase, or camelCase?

5. **Type Organization**: Colocated or centralized?

---

## Small Projects

For small apps (< 20 components, single developer).

```
src/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── about/
│   │   └── page.tsx
│   └── contact/
│       └── page.tsx
├── components/
│   ├── Header.tsx
│   ├── Footer.tsx
│   ├── Button.tsx
│   └── Card.tsx
├── lib/
│   ├── utils.ts
│   └── api.ts
└── types/
    └── index.ts
```

### Characteristics

- Flat component structure
- Single `lib/` folder for utilities
- Centralized types
- No feature modules needed

---

## Medium Projects

For medium apps (20-100 components, small team).

```
src/
├── app/
│   ├── (marketing)/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── about/
│   ├── (dashboard)/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── settings/
│   └── api/
│       └── users/
│           └── route.ts
├── components/
│   ├── ui/
│   │   ├── Button/
│   │   │   ├── index.tsx
│   │   │   ├── Button.test.tsx
│   │   │   └── Button.module.css
│   │   ├── Input/
│   │   └── Card/
│   └── common/
│       ├── Header/
│       └── Footer/
├── features/
│   ├── auth/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── actions.ts
│   │   └── types.ts
│   └── users/
│       ├── components/
│       ├── hooks/
│       └── types.ts
├── hooks/
│   ├── useDebounce.ts
│   └── useLocalStorage.ts
├── lib/
│   ├── utils.ts
│   ├── constants.ts
│   └── validations.ts
├── types/
│   ├── index.ts
│   └── api.ts
└── styles/
    └── globals.css
```

### Characteristics

- Route groups for different layouts
- Folder-per-component for UI primitives
- Feature modules for domain logic
- Shared hooks separate from features
- Growing type definitions

---

## Large Projects

For large apps (100+ components, multiple teams).

```
src/
├── app/
│   ├── (public)/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── pricing/
│   │   └── blog/
│   ├── (auth)/
│   │   ├── layout.tsx
│   │   ├── login/
│   │   └── register/
│   ├── (dashboard)/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── analytics/
│   │   ├── settings/
│   │   └── team/
│   ├── api/
│   │   ├── auth/
│   │   ├── users/
│   │   └── webhooks/
│   └── (admin)/
│       ├── layout.tsx
│       └── users/
├── components/
│   ├── ui/                    # Design system primitives
│   │   ├── Button/
│   │   ├── Input/
│   │   ├── Select/
│   │   ├── Modal/
│   │   ├── Toast/
│   │   └── index.ts           # Barrel export
│   ├── common/                # App-wide composed components
│   │   ├── Header/
│   │   ├── Footer/
│   │   ├── Sidebar/
│   │   └── ErrorBoundary/
│   └── providers/             # Context providers
│       ├── ThemeProvider.tsx
│       └── QueryProvider.tsx
├── features/
│   ├── auth/
│   │   ├── components/
│   │   │   ├── LoginForm/
│   │   │   └── RegisterForm/
│   │   ├── hooks/
│   │   │   └── useAuth.ts
│   │   ├── actions/
│   │   │   ├── login.ts
│   │   │   └── logout.ts
│   │   ├── schemas/
│   │   │   └── auth.schema.ts
│   │   └── types.ts
│   ├── users/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── actions/
│   │   └── types.ts
│   ├── analytics/
│   ├── billing/
│   └── team/
├── hooks/                     # Shared hooks
│   ├── useDebounce.ts
│   ├── useMediaQuery.ts
│   └── useLocalStorage.ts
├── lib/
│   ├── api/
│   │   ├── client.ts          # API client setup
│   │   └── endpoints.ts
│   ├── utils/
│   │   ├── cn.ts
│   │   ├── date.ts
│   │   └── format.ts
│   ├── constants/
│   │   ├── routes.ts
│   │   └── config.ts
│   └── validations/
│       └── common.ts
├── types/
│   ├── index.ts
│   ├── api.ts
│   └── database.ts
├── config/
│   ├── site.ts
│   └── navigation.ts
└── styles/
    ├── globals.css
    └── variables.css
```

### Characteristics

- Multiple route groups by access level
- Design system in `components/ui/`
- Rich feature modules with internal structure
- Separated lib concerns (api, utils, constants)
- Configuration extracted
- May have monorepo considerations

---

## Feature Module Pattern

Each feature is a self-contained module with clear boundaries.

### Feature Structure

```
features/
└── users/
    ├── components/           # Feature-specific components
    │   ├── UserCard/
    │   │   ├── index.tsx
    │   │   └── UserCard.test.tsx
    │   ├── UserList/
    │   └── UserProfile/
    ├── hooks/                # Feature-specific hooks
    │   ├── useUser.ts
    │   └── useUserList.ts
    ├── actions/              # Server actions
    │   ├── createUser.ts
    │   ├── updateUser.ts
    │   └── deleteUser.ts
    ├── schemas/              # Validation schemas
    │   └── user.schema.ts
    ├── api/                  # API calls (if not using Server Components)
    │   └── users.api.ts
    ├── types.ts              # Feature types
    └── index.ts              # Public exports
```

### Public API

```ts
// features/users/index.ts
// Only export what other features need

// Components
export { UserCard } from './components/UserCard'
export { UserList } from './components/UserList'

// Hooks
export { useUser } from './hooks/useUser'

// Types
export type { User, CreateUserInput } from './types'

// Actions (for use in other features)
export { createUser } from './actions/createUser'
```

### Usage Rules

1. Features can import from:
   - `components/ui/*` (design system)
   - `hooks/*` (shared hooks)
   - `lib/*` (utilities)
   - Other features' public exports only

2. Features should NOT:
   - Import internal files from other features
   - Create circular dependencies
   - Modify shared state without clear ownership

---

## Common Conventions

### File Naming

| Pattern | Usage |
|---------|-------|
| `PascalCase.tsx` | React components |
| `camelCase.ts` | Utilities, hooks, actions |
| `kebab-case/` | Folders |
| `SCREAMING_SNAKE.ts` | Constants files |

### Folder-per-Component Pattern

```
Button/
├── index.tsx           # Main component export
├── Button.tsx          # Component implementation (optional)
├── Button.module.css   # Styles
├── Button.test.tsx     # Tests
├── Button.types.ts     # Types (if complex)
└── Button.stories.tsx  # Storybook (if used)
```

### Import Order Convention

```tsx
// 1. React/Next.js
import { useState, useEffect } from 'react'
import { useRouter } from 'next/navigation'
import Image from 'next/image'

// 2. Third-party libraries
import { z } from 'zod'
import { format } from 'date-fns'

// 3. Internal aliases - lib/utils
import { cn } from '@/lib/utils'
import { api } from '@/lib/api'

// 4. Internal aliases - hooks
import { useAuth } from '@/hooks/useAuth'

// 5. Internal aliases - components
import { Button } from '@/components/ui/Button'

// 6. Feature imports
import { UserCard } from '@/features/users'

// 7. Relative imports
import { localHelper } from './helpers'

// 8. Types (often at end or with their respective imports)
import type { User } from '@/types'

// 9. Styles (always last)
import styles from './Component.module.css'
```

### Path Alias Configuration

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@/components/*": ["./src/components/*"],
      "@/features/*": ["./src/features/*"],
      "@/hooks/*": ["./src/hooks/*"],
      "@/lib/*": ["./src/lib/*"],
      "@/types/*": ["./src/types/*"]
    }
  }
}
```
