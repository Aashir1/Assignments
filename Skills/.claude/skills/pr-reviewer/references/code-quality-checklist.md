# Code Quality Review Checklist
 
## Table of Contents
- Syntax and Formatting Issues
- Logical Issues and Bugs
- Structural Issues
- Code Consistency
- Common Anti-patterns
 
## Syntax and Formatting Issues
 
### TypeScript/JavaScript Syntax
- Missing semicolons (if project uses them)
- Incorrect use of `let` vs `const` (prefer `const` when value doesn't change)
- Unused variables or imports
- Missing or incorrect type annotations
- Use of deprecated syntax or APIs
- Inconsistent quote style (single vs double)
- Missing or extra commas in objects/arrays
- Incorrect destructuring syntax
 
**Check for:**
```tsx
// Bad
let data = await fetch() // Should be const
import { unused } from 'lib' // Unused import
const onClick = (e) => {} // Missing type for e
 
// Good
const data = await fetch()
const onClick = (e: React.MouseEvent) => {}
```
 
### Formatting Consistency
- Inconsistent indentation (tabs vs spaces)
- Inconsistent line endings
- Missing newlines at end of file
- Excessive or missing whitespace
- Line length violations (typically >100-120 chars)
- Inconsistent formatting in similar code blocks
 
**Check for:**
- Does the code follow the project's Prettier/ESLint config?
- Are indentation levels consistent throughout the file?
- Is spacing around operators consistent?
 
### Import Organization
- Imports should be organized in logical groups
- External imports before internal imports
- Remove unused imports
- Use absolute imports consistently (if configured)
- No circular dependencies
 
**Good:**
```tsx
// External libraries
import React, { useState, useEffect } from 'react';
import { NextPage } from 'next';
 
// Internal modules
import { Button } from '@/components/ui/button';
import { useAuth } from '@/hooks/useAuth';
import { api } from '@/lib/api';
 
// Types
import type { User } from '@/types';
```
 
## Logical Issues and Bugs
 
### Null/Undefined Checks
- Missing null checks before accessing properties
- Incorrect use of nullish coalescing vs OR operator
- Not handling loading/error states
- Accessing array elements without bounds checking
 
**Common issues:**
```tsx
// Bad
const userName = user.name; // user might be null
const value = data[0].id; // array might be empty
 
// Good
const userName = user?.name ?? 'Guest';
const value = data[0]?.id;
```
 
### Async/Await Issues
- Missing `await` on promises
- Missing error handling in async functions
- Not handling promise rejections
- Race conditions in concurrent operations
- Unnecessary async/await
 
**Common issues:**
```tsx
// Bad
async function fetchData() {
  const data = api.getData(); // Missing await
  return data;
}
 
useEffect(() => {
  fetchData(); // Unhandled promise
}, []);
 
// Good
async function fetchData() {
  try {
    const data = await api.getData();
    return data;
  } catch (error) {
    console.error('Failed to fetch data:', error);
    throw error;
  }
}
 
useEffect(() => {
  fetchData().catch(console.error);
}, []);
```
 
### State Updates
- Stale closures in useEffect
- Missing dependencies in useEffect
- Calling setState during render
- Not using functional updates when depending on previous state
- Infinite loops from effect dependencies
 
**Common issues:**
```tsx
// Bad
useEffect(() => {
  fetchData(userId); // Missing userId in dependencies
}, []);
 
setCount(count + 1); // May use stale value
 
// Good
useEffect(() => {
  fetchData(userId);
}, [userId]);
 
setCount(prev => prev + 1);
```
 
### Conditional Logic
- Unreachable code
- Incorrect boolean logic
- Missing edge cases
- Overly complex nested conditions
- Not handling all switch cases
 
**Common issues:**
```tsx
// Bad
if (condition) {
  return result;
}
return result; // Duplicate return
 
if (user && user.age > 18 && user.age < 65 && user.verified && !user.banned && user.active) {
  // Too complex
}
 
// Good
if (condition) {
  return result;
}
return alternativeResult;
 
function isEligibleUser(user: User): boolean {
  if (!user.verified || user.banned || !user.active) return false;
  return user.age > 18 && user.age < 65;
}
```
 
### Memory Leaks
- Missing cleanup in useEffect
- Not canceling subscriptions
- Not clearing timers/intervals
- Updating state on unmounted components
 
**Common issues:**
```tsx
// Bad
useEffect(() => {
  const interval = setInterval(doSomething, 1000);
  const subscription = api.subscribe(onData);
  // No cleanup
}, []);
 
// Good
useEffect(() => {
  const interval = setInterval(doSomething, 1000);
  const subscription = api.subscribe(onData);
 
  return () => {
    clearInterval(interval);
    subscription.unsubscribe();
  };
}, []);
```
 
## Structural Issues
 
### Component Organization
- Components doing too much (violating single responsibility)
- Logic that should be extracted to custom hooks
- Duplicate code across components
- Missing component composition opportunities
- Prop drilling (passing props through many levels)
 
**Check for:**
- Can this component be split into smaller, focused components?
- Is business logic properly separated from presentation?
- Are there repeated patterns that could be abstracted?
 
### File Organization
- Misplaced files (wrong directory structure)
- Missing index files for clean imports
- Overly deep nesting
- Mixing concerns in single file
- Files that are too large (>300-400 lines often indicates issues)
 
### Separation of Concerns
- API calls in components (should be in separate service layer)
- Business logic in presentation components
- Mixing data fetching with rendering logic
- Utility functions not extracted to proper modules
 
**Bad:**
```tsx
function UserProfile() {
  const [user, setUser] = useState(null);
 
  useEffect(() => {
    fetch('/api/user')
      .then(r => r.json())
      .then(data => setUser(data));
  }, []);
 
  const formatUserName = (name) => {
    // Complex formatting logic
    return formatted;
  };
 
  return <div>{formatUserName(user?.name)}</div>;
}
```
 
**Good:**
```tsx
// hooks/useUser.ts
function useUser() {
  const [user, setUser] = useState<User | null>(null);
 
  useEffect(() => {
    userService.fetchCurrentUser()
      .then(setUser)
      .catch(console.error);
  }, []);
 
  return user;
}
 
// utils/formatters.ts
export function formatUserName(name: string): string {
  // Complex formatting logic
  return formatted;
}
 
// components/UserProfile.tsx
function UserProfile() {
  const user = useUser();
  return <div>{user && formatUserName(user.name)}</div>;
}
```
 
## Code Consistency
 
### Naming Conventions
- Inconsistent naming styles (camelCase vs PascalCase vs snake_case)
- Unclear or misleading variable names
- Non-descriptive names (`data`, `temp`, `x`)
- Inconsistent naming patterns across similar functions
- Not following project conventions
 
**Check for:**
```tsx
// Bad
const d = new Date();
const UserData = userData; // Wrong casing
function get_user() {} // Wrong convention
 
// Good
const currentDate = new Date();
const userData = fetchedUserData;
function getUser() {}
```
 
### Pattern Consistency
- Inconsistent error handling approaches
- Mixed promise and async/await patterns
- Inconsistent state management approaches
- Different patterns for similar operations
- Not following established project patterns
 
**Check for:**
- Does this PR introduce new patterns when existing ones should be used?
- Is error handling consistent with the rest of the codebase?
- Are API calls made consistently?
 
### Style Consistency
- Mixing component declaration styles (arrow functions vs function declarations)
- Inconsistent prop destructuring
- Mixed use of default exports vs named exports
- Inconsistent use of optional chaining
 
**Project should be consistent in:**
```tsx
// Choose one style and stick to it
 
// Arrow function components
const Component = () => <div />;
export default Component;
 
// OR function declaration components
export default function Component() {
  return <div />;
}
```
 
## Common Anti-patterns
 
### React Anti-patterns
- Creating components inside other components
- Inline function definitions passed to child components (without memoization when needed)
- Mutating props or state directly
- Using index as key in dynamic lists
- Overusing Context (Context API for every state)
- Props spreading without discrimination
 
**Avoid:**
```tsx
// Bad - Component inside component
function Parent() {
  function Child() { // Re-created on every render
    return <div />;
  }
  return <Child />;
}
 
// Bad - Unnecessary inline functions
{items.map(item => (
  <Item key={item.id} onClick={() => handleClick(item.id)} />
))}
 
// Good - Extract component
function Child() {
  return <div />;
}
 
function Parent() {
  return <Child />;
}
 
// Good - Memoize if necessary
const handleClick = useCallback((id: string) => {
  // Handle click
}, []);
```
 
### Next.js Anti-patterns
- Using `useEffect` to fetch data in Server Components
- Marking components as `'use client'` unnecessarily
- Not leveraging built-in Image optimization
- Fetching same data multiple times (not using React's fetch cache)
- Incorrect use of dynamic imports
 
**Avoid:**
```tsx
// Bad - Server Component using client-side fetching
export default function Page() {
  const [data, setData] = useState(null);
 
  useEffect(() => {
    fetch('/api/data').then(r => r.json()).then(setData);
  }, []);
 
  return <div>{data?.title}</div>;
}
 
// Good - Server Component with server-side fetching
export default async function Page() {
  const data = await fetch('/api/data').then(r => r.json());
  return <div>{data.title}</div>;
}
```
 
### TypeScript Anti-patterns
- Using `any` type liberally
- Type assertions without justification (`as SomeType`)
- Not defining interfaces for component props
- Ignoring TypeScript errors with `@ts-ignore`
- Overly complex type definitions
 
**Avoid:**
```tsx
// Bad
const data: any = await fetch();
const user = data as User; // @ts-ignore
 
// Good
interface ApiResponse {
  user: User;
}
const data: ApiResponse = await fetch();
const user = data.user;
```
 
### Performance Anti-patterns
- Unnecessary re-renders
- No code splitting for large bundles
- Synchronous operations blocking render
- Not memoizing expensive computations
- Large bundle sizes from improper imports
 
**Avoid:**
```tsx
// Bad - Importing entire library
import _ from 'lodash';
 
// Good - Tree-shakeable import
import debounce from 'lodash/debounce';
 
// Bad - No memoization of expensive operation
function Component({ items }) {
  const processed = expensiveOperation(items); // Runs every render
  return <div>{processed.length}</div>;
}
 
// Good - Memoized
function Component({ items }) {
  const processed = useMemo(() => expensiveOperation(items), [items]);
  return <div>{processed.length}</div>;
}
```
 
## Review Process Tips
 
### Severity Levels
Categorize issues by severity:
 
1. **Critical**: Bugs, security vulnerabilities, breaking changes
2. **Major**: Performance issues, poor architecture, significant code quality problems
3. **Minor**: Style inconsistencies, minor optimizations, suggestions
4. **Nitpick**: Personal preferences, very minor formatting
 
### What to Focus On
Priority order:
1. Correctness and bugs
2. Security vulnerabilities
3. Performance issues
4. Architecture and maintainability
5. Code quality and readability
6. Style and formatting
 
### Constructive Feedback
- Explain WHY something is an issue
- Suggest concrete solutions
- Link to documentation when relevant
- Acknowledge good patterns and improvements
- Be respectful and educational