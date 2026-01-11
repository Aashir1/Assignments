# Styling Guide

Comprehensive patterns for styling Next.js/React applications.

## Table of Contents

1. [Tailwind CSS](#tailwind-css)
2. [CSS Modules](#css-modules)
3. [Styled Components](#styled-components)
4. [Choosing an Approach](#choosing-an-approach)

---

## Tailwind CSS

Utility-first CSS framework. Best for rapid development and consistent design systems.

### Setup in Next.js

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

```js
// tailwind.config.js
module.exports = {
  content: [
    './src/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        brand: {
          50: '#f0f9ff',
          500: '#0ea5e9',
          900: '#0c4a6e',
        },
      },
    },
  },
  plugins: [],
}
```

### Component Patterns

#### Variant-Based Components

```tsx
import { cva, type VariantProps } from 'class-variance-authority'
import { cn } from '@/lib/utils'

const buttonVariants = cva(
  'inline-flex items-center justify-center rounded-md font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive: 'bg-destructive text-destructive-foreground hover:bg-destructive/90',
        outline: 'border border-input bg-background hover:bg-accent',
        ghost: 'hover:bg-accent hover:text-accent-foreground',
        link: 'text-primary underline-offset-4 hover:underline',
      },
      size: {
        default: 'h-10 px-4 py-2',
        sm: 'h-9 rounded-md px-3',
        lg: 'h-11 rounded-md px-8',
        icon: 'h-10 w-10',
      },
    },
    defaultVariants: {
      variant: 'default',
      size: 'default',
    },
  }
)

interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {}

export function Button({ className, variant, size, ...props }: ButtonProps) {
  return (
    <button
      className={cn(buttonVariants({ variant, size, className }))}
      {...props}
    />
  )
}
```

#### Utility Function for Class Merging

```ts
// lib/utils.ts
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

#### Responsive Design

```tsx
<div className="
  grid
  grid-cols-1
  md:grid-cols-2
  lg:grid-cols-3
  gap-4
  p-4
  md:p-6
  lg:p-8
">
  {items.map(item => <Card key={item.id} {...item} />)}
</div>
```

#### Dark Mode

```tsx
// tailwind.config.js
module.exports = {
  darkMode: 'class', // or 'media'
  // ...
}

// Component usage
<div className="bg-white dark:bg-gray-900 text-gray-900 dark:text-white">
  Content adapts to theme
</div>
```

#### Animation Classes

```tsx
// Hover effects
<button className="transition-all duration-200 hover:scale-105 hover:shadow-lg">
  Hover me
</button>

// Loading spinner
<div className="animate-spin h-5 w-5 border-2 border-primary border-t-transparent rounded-full" />

// Fade in
<div className="animate-in fade-in duration-500">
  Fading content
</div>
```

### Best Practices

- Use `@apply` sparingly - prefer utility classes in JSX
- Extract common patterns to components, not CSS
- Use CSS variables for theming via `theme.extend`
- Prefer semantic color names (`bg-primary`) over specific colors (`bg-blue-500`)

---

## CSS Modules

Component-scoped CSS with no runtime cost. Best for projects preferring traditional CSS.

### File Structure

```
Button/
├── Button.tsx
├── Button.module.css
└── Button.types.ts
```

### Basic Usage

```css
/* Button.module.css */
.button {
  padding: 0.5rem 1rem;
  border-radius: 0.375rem;
  font-weight: 500;
  transition: all 0.2s ease;
}

.button:hover {
  transform: translateY(-1px);
}

.primary {
  background-color: var(--color-primary);
  color: white;
}

.secondary {
  background-color: var(--color-gray-200);
  color: var(--color-gray-900);
}

.large {
  padding: 0.75rem 1.5rem;
  font-size: 1.125rem;
}
```

```tsx
// Button.tsx
import styles from './Button.module.css'

interface ButtonProps {
  variant?: 'primary' | 'secondary'
  size?: 'default' | 'large'
  children: React.ReactNode
}

export function Button({
  variant = 'primary',
  size = 'default',
  children
}: ButtonProps) {
  const classes = [
    styles.button,
    styles[variant],
    size === 'large' && styles.large,
  ].filter(Boolean).join(' ')

  return <button className={classes}>{children}</button>
}
```

### Composition with classnames

```tsx
import classNames from 'classnames'
import styles from './Card.module.css'

export function Card({ elevated, children }: CardProps) {
  return (
    <div className={classNames(styles.card, {
      [styles.elevated]: elevated,
    })}>
      {children}
    </div>
  )
}
```

### Global Styles Integration

```css
/* styles/globals.css */
:root {
  --color-primary: #0ea5e9;
  --color-gray-200: #e5e7eb;
  --color-gray-900: #111827;
}

/* Can use in modules */
.button {
  background-color: var(--color-primary);
}
```

### Media Queries

```css
.container {
  padding: 1rem;
}

@media (min-width: 768px) {
  .container {
    padding: 2rem;
  }
}

@media (min-width: 1024px) {
  .container {
    padding: 3rem;
    max-width: 1200px;
    margin: 0 auto;
  }
}
```

---

## Styled Components

CSS-in-JS with dynamic styling. Best for component libraries and complex theming.

### Setup

```bash
npm install styled-components
npm install -D @types/styled-components
```

```tsx
// lib/registry.tsx
'use client'

import { useState } from 'react'
import { useServerInsertedHTML } from 'next/navigation'
import { ServerStyleSheet, StyleSheetManager } from 'styled-components'

export function StyledComponentsRegistry({ children }: { children: React.ReactNode }) {
  const [sheet] = useState(() => new ServerStyleSheet())

  useServerInsertedHTML(() => {
    const styles = sheet.getStyleElement()
    sheet.instance.clearTag()
    return <>{styles}</>
  })

  if (typeof window !== 'undefined') return <>{children}</>

  return (
    <StyleSheetManager sheet={sheet.instance}>
      {children}
    </StyleSheetManager>
  )
}
```

### Basic Components

```tsx
'use client'

import styled from 'styled-components'

const Button = styled.button<{ $variant?: 'primary' | 'secondary' }>`
  padding: 0.5rem 1rem;
  border-radius: 0.375rem;
  font-weight: 500;
  border: none;
  cursor: pointer;
  transition: all 0.2s ease;

  background-color: ${props =>
    props.$variant === 'secondary' ? '#e5e7eb' : '#0ea5e9'};
  color: ${props =>
    props.$variant === 'secondary' ? '#111827' : 'white'};

  &:hover {
    transform: translateY(-1px);
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
  }

  &:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }
`

export { Button }
```

### Theming

```tsx
// styles/theme.ts
export const lightTheme = {
  colors: {
    primary: '#0ea5e9',
    background: '#ffffff',
    text: '#111827',
    border: '#e5e7eb',
  },
  spacing: {
    sm: '0.5rem',
    md: '1rem',
    lg: '1.5rem',
  },
}

export const darkTheme = {
  colors: {
    primary: '#38bdf8',
    background: '#111827',
    text: '#f9fafb',
    border: '#374151',
  },
  spacing: lightTheme.spacing,
}

export type Theme = typeof lightTheme
```

```tsx
'use client'

import styled, { ThemeProvider } from 'styled-components'
import { lightTheme, darkTheme } from '@/styles/theme'

const Card = styled.div`
  background: ${props => props.theme.colors.background};
  color: ${props => props.theme.colors.text};
  border: 1px solid ${props => props.theme.colors.border};
  padding: ${props => props.theme.spacing.md};
  border-radius: 0.5rem;
`

export function App() {
  const [isDark, setIsDark] = useState(false)

  return (
    <ThemeProvider theme={isDark ? darkTheme : lightTheme}>
      <Card>Themed content</Card>
    </ThemeProvider>
  )
}
```

### Extending Components

```tsx
const Button = styled.button`
  padding: 0.5rem 1rem;
  border-radius: 0.375rem;
`

const PrimaryButton = styled(Button)`
  background: #0ea5e9;
  color: white;
`

const IconButton = styled(Button)`
  padding: 0.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
`
```

### Animation

```tsx
import styled, { keyframes } from 'styled-components'

const fadeIn = keyframes`
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
`

const AnimatedCard = styled.div`
  animation: ${fadeIn} 0.3s ease-out;
`
```

---

## Choosing an Approach

| Criteria | Tailwind | CSS Modules | Styled Components |
|----------|----------|-------------|-------------------|
| Learning curve | Medium | Low | Medium |
| Bundle size | Small (purged) | Zero runtime | ~12kb runtime |
| SSR support | Native | Native | Requires setup |
| Dynamic styles | Limited | Limited | Excellent |
| Design systems | Excellent | Good | Excellent |
| Type safety | Via CVA | Manual | Built-in |
| IDE support | Plugin needed | Native | Plugin needed |

### When to Choose Each

**Tailwind CSS**
- Rapid prototyping
- Team consistency important
- Design system with defined tokens
- Smaller bundle size priority

**CSS Modules**
- Traditional CSS preference
- Migration from existing CSS
- Zero runtime overhead critical
- Simple styling needs

**Styled Components**
- Complex dynamic theming
- Component library development
- Prop-based style variations
- Strong TypeScript integration needed
