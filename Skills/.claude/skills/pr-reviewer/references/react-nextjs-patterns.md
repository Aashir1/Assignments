# React and Next.js Code Review Patterns
 
## Table of Contents
- Component Structure and Organization
- State Management Best Practices
- Performance Optimization
- Type Safety with TypeScript
- Hooks and Side Effects
- Routing and Navigation (Next.js)
- Data Fetching Patterns (Next.js)
- SEO and Metadata (Next.js)
- Security Best Practices
- Testing Patterns
 
## Component Structure and Organization
 
### Component File Organization
- One component per file
- Co-locate related files (styles, tests, types)
- Use meaningful, descriptive names (PascalCase for components)
- Separate presentational and container components when complexity warrants
 
### Component Design
- Keep components small and focused (single responsibility)
- Prefer function components over class components
- Use composition over inheritance
- Props should be explicitly typed (TypeScript interfaces)
 
**Good:**
```tsx
interface UserCardProps {
  user: User;
  onEdit: (id: string) => void;
}
 
export function UserCard({ user, onEdit }: UserCardProps) {
  return (
    <div className="user-card">
      <h3>{user.name}</h3>
      <button onClick={() => onEdit(user.id)}>Edit</button>
    </div>
  );
}
```
 
**Bad:**
```tsx
// No types, multiple responsibilities
export function UserSection({ user, posts, comments, onEdit, onDelete, showModal }) {
  // 200+ lines of mixed concerns
}
```
 
## State Management Best Practices
 
### Local State
- Use `useState` for simple component state
- Use `useReducer` for complex state logic or multiple related values
- Avoid prop drilling - use Context or state management library when needed
 
### State Initialization
- Initialize state with the correct type
- Avoid unnecessary re-initializations
- Use lazy initialization for expensive computations
 
**Good:**
```tsx
const [count, setCount] = useState(0);
const [user, setUser] = useState<User | null>(null);
const [data] = useState(() => expensiveComputation());
```
 
**Bad:**
```tsx
const [count, setCount] = useState(); // No type
const [data] = useState(expensiveComputation()); // Runs on every render
```
 
### State Updates
- Use functional updates when new state depends on previous state
- Batch related state updates together
- Never mutate state directly
 
**Good:**
```tsx
setCount(prev => prev + 1);
setItems(prev => [...prev, newItem]);
```
 
**Bad:**
```tsx
setCount(count + 1); // May use stale value
items.push(newItem); setItems(items); // Direct mutation
```
 
## Performance Optimization
 
### Memoization
- Use `useMemo` for expensive calculations
- Use `useCallback` for function references passed as props
- Use `React.memo` for components that render often with same props
- Don't over-optimize - profile first
 
**Good:**
```tsx
const expensiveValue = useMemo(() => computeExpensiveValue(a, b), [a, b]);
const handleClick = useCallback(() => doSomething(id), [id]);
```
 
**Bad:**
```tsx
// Unnecessary memoization of simple operations
const sum = useMemo(() => a + b, [a, b]);
```
 
### List Rendering
- Always use stable, unique keys (never index)
- Avoid creating functions in render for list items
- Consider virtualization for long lists
 
**Good:**
```tsx
{users.map(user => <UserCard key={user.id} user={user} />)}
```
 
**Bad:**
```tsx
{users.map((user, index) => <UserCard key={index} user={user} />)}
```
 
### Code Splitting
- Use dynamic imports for large components
- Implement route-based code splitting
- Lazy load non-critical components
 
```tsx
const HeavyComponent = lazy(() => import('./HeavyComponent'));
```
 
## Type Safety with TypeScript
 
### Component Props
- Define explicit interfaces for all props
- Use discriminated unions for variant props
- Avoid `any` type - use `unknown` if type is truly unknown
 
**Good:**
```tsx
interface ButtonProps {
  variant: 'primary' | 'secondary' | 'danger';
  onClick: () => void;
  disabled?: boolean;
  children: React.ReactNode;
}
```
 
**Bad:**
```tsx
function Button(props: any) { } // No type safety
```
 
### Event Handlers
- Use proper event types from React
- Don't use generic `any` for events
 
**Good:**
```tsx
const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  setValue(e.target.value);
};
```
 
### Generic Types
- Use generics for reusable components
- Provide sensible defaults when possible
 
```tsx
interface SelectProps<T> {
  options: T[];
  value: T;
  onChange: (value: T) => void;
  renderOption: (option: T) => React.ReactNode;
}
```
 
## Hooks and Side Effects
 
### useEffect Best Practices
- Include all dependencies in dependency array
- Clean up side effects (subscriptions, timers)
- Separate unrelated effects
- Use `useLayoutEffect` only when measuring DOM
 
**Good:**
```tsx
useEffect(() => {
  const subscription = api.subscribe(id, callback);
  return () => subscription.unsubscribe();
}, [id, callback]);
```
 
**Bad:**
```tsx
useEffect(() => {
  // Multiple unrelated effects
  fetchData();
  startTimer();
  subscribeToEvents();
  // No cleanup, missing dependencies
});
```
 
### Custom Hooks
- Extract reusable logic into custom hooks
- Follow naming convention: `use` prefix
- Return values in a consistent format
 
**Good:**
```tsx
function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);
 
  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
 
  return debouncedValue;
}
```
 
### Ref Usage
- Use refs for DOM access, not state
- Use `useImperativeHandle` sparingly
- Prefer declarative over imperative code
 
## Routing and Navigation (Next.js)
 
### App Router (Next.js 13+)
- Use Server Components by default
- Add `'use client'` only when needed (interactivity, hooks, browser APIs)
- Leverage parallel routes and intercepting routes appropriately
- Use route groups for organization without affecting URL structure
 
### File-based Routing
- Use proper file naming: `page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`
- Implement loading and error states
- Use dynamic routes: `[id]`, `[...slug]`
- Leverage route handlers for API endpoints: `route.ts`
 
### Navigation
- Use `<Link>` component for client-side navigation
- Use `useRouter` hook for programmatic navigation
- Prefetch important routes
 
**Good:**
```tsx
import Link from 'next/link';
 
<Link href="/dashboard" prefetch={true}>
  Dashboard
</Link>
```
 
## Data Fetching Patterns (Next.js)
 
### Server Components
- Fetch data directly in Server Components
- Use async/await for data fetching
- Leverage streaming and Suspense
- No useState or useEffect needed
 
**Good:**
```tsx
async function UserProfile({ id }: { id: string }) {
  const user = await fetchUser(id);
  return <div>{user.name}</div>;
}
```
 
### Client Components
- Use SWR or React Query for client-side data fetching
- Implement proper loading and error states
- Handle stale data appropriately
 
### Static and Dynamic Rendering
- Use Static Generation (SSG) for content that doesn't change often
- Use Server-Side Rendering (SSR) for personalized content
- Use Incremental Static Regeneration (ISR) for updating static content
- Understand force-dynamic and force-static
 
**Static Generation:**
```tsx
// App Router - default is static
export default async function Page() {
  const data = await fetch('https://api.example.com/data');
  return <div>{data.title}</div>;
}
```
 
**Dynamic Rendering:**
```tsx
export const dynamic = 'force-dynamic';
 
export default async function Page() {
  const data = await fetch('https://api.example.com/data', { cache: 'no-store' });
  return <div>{data.title}</div>;
}
```
 
### Caching
- Understand Next.js caching layers: Request Memoization, Data Cache, Full Route Cache
- Use appropriate cache options: `force-cache`, `no-store`
- Implement revalidation strategies
- Use `revalidatePath` and `revalidateTag` for on-demand revalidation
 
## SEO and Metadata (Next.js)
 
### Metadata API
- Use Metadata API for static metadata
- Use `generateMetadata` for dynamic metadata
- Include Open Graph and Twitter Card metadata
- Set proper canonical URLs
 
**Good:**
```tsx
export const metadata: Metadata = {
  title: 'Home',
  description: 'Welcome to our site',
  openGraph: {
    title: 'Home',
    description: 'Welcome to our site',
    images: ['/og-image.jpg'],
  },
};
```
 
**Dynamic Metadata:**
```tsx
export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const product = await fetchProduct(params.id);
  return {
    title: product.name,
    description: product.description,
  };
}
```
 
### Image Optimization
- Use Next.js Image component
- Provide width and height or use `fill` with proper parent positioning
- Use appropriate loading strategy (`lazy` or `eager`)
- Optimize image formats (WebP, AVIF)
 
**Good:**
```tsx
import Image from 'next/image';
 
<Image
  src="/hero.jpg"
  alt="Hero image"
  width={1200}
  height={600}
  priority
/>
```
 
## Security Best Practices
 
### XSS Prevention
- Never use `dangerouslySetInnerHTML` unless absolutely necessary
- Sanitize user input before rendering
- Use proper Content Security Policy headers
 
### Authentication
- Use secure, httpOnly cookies for tokens
- Implement CSRF protection
- Validate sessions server-side
- Use environment variables for secrets (never commit)
 
### API Routes
- Validate and sanitize all inputs
- Implement rate limiting
- Use proper HTTP methods (GET, POST, PUT, DELETE)
- Return appropriate status codes
- Validate authentication/authorization before processing
 
**Good:**
```tsx
export async function POST(request: Request) {
  const session = await getServerSession();
  if (!session) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }
 
  const body = await request.json();
  const validatedData = schema.parse(body); // Use zod or similar
 
  // Process request
  return NextResponse.json(result);
}
```
 
### Environment Variables
- Use `NEXT_PUBLIC_` prefix only for client-exposed variables
- Never expose API keys or secrets to client
- Validate environment variables at build time
 
## Testing Patterns
 
### Unit Testing
- Test components in isolation
- Mock external dependencies
- Test user interactions, not implementation details
- Use React Testing Library
 
**Good:**
```tsx
test('submits form with user input', async () => {
  render(<LoginForm />);
 
  await userEvent.type(screen.getByLabelText('Email'), 'user@example.com');
  await userEvent.type(screen.getByLabelText('Password'), 'password123');
  await userEvent.click(screen.getByRole('button', { name: 'Login' }));
 
  expect(mockLoginFn).toHaveBeenCalledWith('user@example.com', 'password123');
});
```
 
### Integration Testing
- Test component interactions
- Test data flow between components
- Mock API calls appropriately
 
### E2E Testing
- Test critical user flows
- Use Playwright or Cypress
- Test across different browsers
- Implement proper test data setup/teardown