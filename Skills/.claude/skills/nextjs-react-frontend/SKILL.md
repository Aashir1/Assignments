---
name: nextjs-react-frontend
description: Frontend development skill for Next.js and React applications using TypeScript. Use when building new Next.js projects, adding components/pages to existing codebases, implementing React patterns, creating Server/Client Components, handling data fetching, managing state, building forms, or any frontend development task. Trigger with 'create component', 'add page', 'build feature', 'implement form', 'fetch data', or frontend development requests.
---

# Next.js & React Frontend Development

Build production-grade Next.js applications with TypeScript using the App Router (Next.js 13+).

## Core Principles

1. **Server-first**: Default to Server Components. Add `'use client'` only when needed (interactivity, hooks, browser APIs)
2. **Type safety**: Strict TypeScript. No `any`. Define interfaces for all data structures
3. **Colocation**: Keep related code together. Component + styles + types in same directory when cohesive
4. **Composition**: Small, focused components. Compose complex UIs from simple pieces
5. **Consistency**: Match existing patterns in the codebase before introducing new ones

## Project Structure

### Working with Existing Projects

**Always analyze the existing structure first.** Before adding code:

1. **Explore the codebase** to understand current organization:
   - How are components organized? (`/components`, `/features`, domain folders?)
   - Where do hooks live? (`/hooks`, colocated, per-feature?)
   - What's the styling approach? (Tailwind, CSS Modules, styled-components?)
   - How are types organized? (colocated `.types.ts`, global `/types`?)
   - Are there existing patterns for forms, data fetching, state?

2. **Follow established conventions**:
   - If components use `ComponentName/index.tsx` pattern, continue it
   - If the project uses barrel exports, maintain them
   - Match existing naming conventions (PascalCase, camelCase, kebab-case for files)
   - Use the same import alias patterns (`@/`, `~/`, relative)

3. **Only suggest structural changes when:**
   - User explicitly requests reorganization
   - Current structure is causing clear problems
   - Adding a major new feature that needs its own domain

### Recommended Structure for New Projects

Use hybrid structure: shared code by type + features for domain logic.

```
src/
├── app/                    # App Router pages and layouts
│   ├── (auth)/             # Route groups for shared layouts
│   │   ├── login/
│   │   └── register/
│   ├── dashboard/
│   │   ├── page.tsx
│   │   ├── loading.tsx
│   │   └── error.tsx
│   ├── layout.tsx
│   └── page.tsx
├── components/             # Shared UI components
│   ├── ui/                 # Primitives (Button, Input, Card)
│   └── common/             # Composed components (Header, Footer)
├── features/               # Domain-specific modules
│   ├── auth/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── actions.ts      # Server actions
│   │   └── types.ts
│   └── dashboard/
├── hooks/                  # Shared custom hooks
├── lib/                    # Utilities and configurations
│   ├── utils.ts
│   └── constants.ts
├── types/                  # Global TypeScript types
└── styles/                 # Global styles
```

**For detailed patterns**: See [references/project-structure.md](references/project-structure.md)

## Component Patterns

### Server Components (Default)

```tsx
// app/users/page.tsx - Server Component (no directive needed)
import { getUsers } from '@/lib/api'

interface User {
  id: string
  name: string
  email: string
}

export default async function UsersPage() {
  const users = await getUsers()

  return (
    <main>
      <h1>Users</h1>
      <UserList users={users} />
    </main>
  )
}

function UserList({ users }: { users: User[] }) {
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  )
}
```

### Client Components (When Needed)

Add `'use client'` only for:
- Event handlers (onClick, onChange)
- React hooks (useState, useEffect, useContext)
- Browser APIs (window, localStorage)
- Third-party client libraries

```tsx
'use client'

import { useState } from 'react'

interface CounterProps {
  initialCount?: number
}

export function Counter({ initialCount = 0 }: CounterProps) {
  const [count, setCount] = useState(initialCount)

  return (
    <button onClick={() => setCount(c => c + 1)}>
      Count: {count}
    </button>
  )
}
```

### Component Composition Pattern

```tsx
// Compound component pattern for complex UIs
interface CardProps {
  children: React.ReactNode
  className?: string
}

export function Card({ children, className }: CardProps) {
  return <div className={className}>{children}</div>
}

Card.Header = function CardHeader({ children }: { children: React.ReactNode }) {
  return <div className="card-header">{children}</div>
}

Card.Body = function CardBody({ children }: { children: React.ReactNode }) {
  return <div className="card-body">{children}</div>
}

// Usage
<Card>
  <Card.Header>Title</Card.Header>
  <Card.Body>Content</Card.Body>
</Card>
```

## Data Fetching

### Server Component Fetching (Preferred)

```tsx
// Direct async/await in Server Components
async function getData(): Promise<Product[]> {
  const res = await fetch('https://api.example.com/products', {
    next: { revalidate: 3600 } // Revalidate every hour
  })

  if (!res.ok) throw new Error('Failed to fetch')
  return res.json()
}

export default async function ProductsPage() {
  const products = await getData()
  return <ProductGrid products={products} />
}
```

### Parallel Data Fetching

```tsx
export default async function DashboardPage() {
  // Fetch in parallel - don't await sequentially
  const [user, stats, notifications] = await Promise.all([
    getUser(),
    getStats(),
    getNotifications()
  ])

  return (
    <Dashboard user={user} stats={stats} notifications={notifications} />
  )
}
```

### Client-Side Fetching (When Server Components Won't Work)

```tsx
'use client'

import useSWR from 'swr'

const fetcher = (url: string) => fetch(url).then(r => r.json())

export function LiveData() {
  const { data, error, isLoading } = useSWR('/api/live-stats', fetcher, {
    refreshInterval: 5000
  })

  if (isLoading) return <Skeleton />
  if (error) return <ErrorMessage error={error} />

  return <StatsDisplay data={data} />
}
```

## Styling

**First, check what the project already uses.** Match existing patterns.

Multiple approaches supported. Choose based on project needs:

- **Tailwind CSS**: Rapid prototyping, utility-first
- **CSS Modules**: Component-scoped, no runtime cost
- **Styled Components**: Dynamic styling, theming

**For comprehensive patterns**: See [references/styling.md](references/styling.md)

### Tailwind (Most Common)

```tsx
export function Button({ variant = 'primary', children }: ButtonProps) {
  const baseStyles = 'px-4 py-2 rounded-lg font-medium transition-colors'
  const variants = {
    primary: 'bg-blue-600 text-white hover:bg-blue-700',
    secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300',
  }

  return (
    <button className={`${baseStyles} ${variants[variant]}`}>
      {children}
    </button>
  )
}
```

### CSS Modules

```tsx
import styles from './Button.module.css'

export function Button({ children }: { children: React.ReactNode }) {
  return <button className={styles.button}>{children}</button>
}
```

## State Management

### Local State (useState)

```tsx
'use client'

import { useState } from 'react'

export function FilterableList({ items }: { items: Item[] }) {
  const [filter, setFilter] = useState('')

  const filtered = items.filter(item =>
    item.name.toLowerCase().includes(filter.toLowerCase())
  )

  return (
    <>
      <input
        value={filter}
        onChange={(e) => setFilter(e.target.value)}
        placeholder="Filter..."
      />
      <ul>
        {filtered.map(item => <li key={item.id}>{item.name}</li>)}
      </ul>
    </>
  )
}
```

### Shared State (Context)

```tsx
'use client'

import { createContext, useContext, useState, ReactNode } from 'react'

interface ThemeContextType {
  theme: 'light' | 'dark'
  toggle: () => void
}

const ThemeContext = createContext<ThemeContextType | null>(null)

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light')

  const toggle = () => setTheme(t => t === 'light' ? 'dark' : 'light')

  return (
    <ThemeContext.Provider value={{ theme, toggle }}>
      {children}
    </ThemeContext.Provider>
  )
}

export function useTheme() {
  const context = useContext(ThemeContext)
  if (!context) throw new Error('useTheme must be used within ThemeProvider')
  return context
}
```

### URL State (Recommended for Filters/Search)

```tsx
'use client'

import { useSearchParams, useRouter, usePathname } from 'next/navigation'

export function SearchFilter() {
  const searchParams = useSearchParams()
  const router = useRouter()
  const pathname = usePathname()

  const updateFilter = (key: string, value: string) => {
    const params = new URLSearchParams(searchParams)
    if (value) {
      params.set(key, value)
    } else {
      params.delete(key)
    }
    router.push(`${pathname}?${params.toString()}`)
  }

  return (
    <input
      defaultValue={searchParams.get('q') ?? ''}
      onChange={(e) => updateFilter('q', e.target.value)}
    />
  )
}
```

## Form Handling

### Server Actions (Recommended)

```tsx
// features/contact/actions.ts
'use server'

import { z } from 'zod'
import { revalidatePath } from 'next/cache'

const ContactSchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
  message: z.string().min(10),
})

export async function submitContact(formData: FormData) {
  const validated = ContactSchema.safeParse({
    name: formData.get('name'),
    email: formData.get('email'),
    message: formData.get('message'),
  })

  if (!validated.success) {
    return { error: validated.error.flatten().fieldErrors }
  }

  await saveToDatabase(validated.data)
  revalidatePath('/contact')
  return { success: true }
}
```

```tsx
// features/contact/components/ContactForm.tsx
'use client'

import { useActionState } from 'react'
import { submitContact } from '../actions'

export function ContactForm() {
  const [state, formAction, pending] = useActionState(submitContact, null)

  return (
    <form action={formAction}>
      <input name="name" placeholder="Name" required />
      {state?.error?.name && <span>{state.error.name}</span>}

      <input name="email" type="email" placeholder="Email" required />
      {state?.error?.email && <span>{state.error.email}</span>}

      <textarea name="message" placeholder="Message" required />
      {state?.error?.message && <span>{state.error.message}</span>}

      <button type="submit" disabled={pending}>
        {pending ? 'Sending...' : 'Send'}
      </button>

      {state?.success && <p>Message sent!</p>}
    </form>
  )
}
```

## Routing Patterns

### Dynamic Routes

```tsx
// app/products/[id]/page.tsx
interface Props {
  params: Promise<{ id: string }>
}

export default async function ProductPage({ params }: Props) {
  const { id } = await params
  const product = await getProduct(id)

  if (!product) notFound()

  return <ProductDetails product={product} />
}

// Generate static params for SSG
export async function generateStaticParams() {
  const products = await getProducts()
  return products.map(p => ({ id: p.id }))
}
```

### Route Groups and Layouts

```tsx
// app/(marketing)/layout.tsx - Shared layout for marketing pages
export default function MarketingLayout({ children }: { children: React.ReactNode }) {
  return (
    <>
      <MarketingHeader />
      <main>{children}</main>
      <MarketingFooter />
    </>
  )
}

// app/(dashboard)/layout.tsx - Different layout for dashboard
export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex">
      <Sidebar />
      <main className="flex-1">{children}</main>
    </div>
  )
}
```

### Loading and Error States

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return <DashboardSkeleton />
}

// app/dashboard/error.tsx
'use client'

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string }
  reset: () => void
}) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={reset}>Try again</button>
    </div>
  )
}
```

## API Routes

```tsx
// app/api/users/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { z } from 'zod'

const CreateUserSchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
})

export async function GET() {
  const users = await db.user.findMany()
  return NextResponse.json(users)
}

export async function POST(request: NextRequest) {
  try {
    const body = await request.json()
    const validated = CreateUserSchema.parse(body)

    const user = await db.user.create({ data: validated })
    return NextResponse.json(user, { status: 201 })
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json({ errors: error.errors }, { status: 400 })
    }
    return NextResponse.json({ error: 'Internal error' }, { status: 500 })
  }
}
```

## Performance Patterns

### Dynamic Imports for Heavy Components

```tsx
import dynamic from 'next/dynamic'

const HeavyChart = dynamic(() => import('@/components/Chart'), {
  loading: () => <ChartSkeleton />,
  ssr: false // Disable SSR for client-only libraries
})
```

### Image Optimization

```tsx
import Image from 'next/image'

export function Avatar({ src, name }: { src: string; name: string }) {
  return (
    <Image
      src={src}
      alt={name}
      width={40}
      height={40}
      className="rounded-full"
      priority={false}
    />
  )
}
```

### Memoization (Use Sparingly)

```tsx
'use client'

import { useMemo, memo } from 'react'

// Memoize expensive calculations
function ExpensiveList({ items, filter }: Props) {
  const filtered = useMemo(
    () => items.filter(i => expensiveFilter(i, filter)),
    [items, filter]
  )

  return <List items={filtered} />
}

// Memoize components receiving object/array props
const ListItem = memo(function ListItem({ item }: { item: Item }) {
  return <div>{item.name}</div>
})
```

## Resources

### references/

- **project-structure.md**: Detailed project organization patterns for different app sizes
- **styling.md**: Comprehensive styling guide for Tailwind, CSS Modules, and Styled Components
