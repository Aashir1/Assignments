---
name: pr-reviewer
description: Comprehensive pull request review for React and Next.js projects. Use when reviewing code changes in pull requests to identify syntax errors, logical bugs, structural issues, code quality problems, and ensure consistency across the codebase. Covers React components, Next.js App Router patterns, TypeScript usage, state management, performance optimization, security vulnerabilities, and adherence to best practices. Applies to .tsx, .ts, .jsx, and .js files.
---
 
# PR Reviewer
 
## Overview
 
Perform comprehensive code reviews for React and Next.js pull requests. Analyze changed files to identify syntax errors, logical bugs, structural issues, and inconsistencies. Ensure code quality, maintainability, and adherence to best practices.
 
## Review Workflow
 
Follow this sequential process for reviewing pull requests:
 
### 1. Understand the Changes
 
**Identify what changed:**
- Use `gh pr diff <PR_NUMBER>` or `git diff` to see the actual changes
- Focus on the lines that were added, modified, or removed
- Understand the scope: new feature, bug fix, refactoring, or optimization
 
**Gather context:**
- Read the PR description to understand the intent
- Check linked issues or tickets
- Review commit messages for additional context
- Identify which files and components are affected
 
### 2. Load Best Practices Reference
 
**For React/Next.js code review, read the appropriate reference:**
 
```bash
# Read comprehensive React/Next.js patterns and best practices
Read references/react-nextjs-patterns.md
```
 
This file contains:
- Component structure and organization patterns
- State management best practices
- Performance optimization techniques
- TypeScript usage guidelines
- React hooks and side effects patterns
- Next.js routing and data fetching (App Router and Pages Router)
- SEO and metadata handling
- Security best practices
- Testing patterns
 
### 3. Analyze Code Quality
 
**Read the code quality checklist:**
 
```bash
# Read detailed checklist for identifying issues
Read references/code-quality-checklist.md
```
 
This file provides:
- Syntax and formatting issue detection
- Common logical bugs and errors
- Structural and architectural concerns
- Code consistency guidelines
- Anti-patterns to avoid
- Review severity classification
 
### 4. Perform Systematic Review
 
Review the PR changes across these dimensions:
 
#### A. Syntax and Type Safety
- TypeScript type annotations complete and correct
- No implicit `any` types
- Proper interface definitions for props and state
- Event handlers have correct types
- Imports are organized and unused ones removed
- No syntax errors or deprecated API usage
 
#### B. Logical Correctness
- Null/undefined checks before property access
- Proper async/await usage and error handling
- State updates use functional form when depending on previous state
- Effect dependencies are complete and correct
- No race conditions or timing issues
- Edge cases are handled
 
#### C. React/Next.js Best Practices
- Components follow single responsibility principle
- Proper use of Server vs Client Components (Next.js 13+)
- Hooks are used correctly (rules of hooks)
- Memoization is applied appropriately (not over-optimized)
- List items have stable, unique keys (not array index)
- Data fetching follows Next.js patterns (SSG, SSR, ISR)
- Metadata API used correctly for SEO
 
#### D. Performance
- No unnecessary re-renders
- Expensive computations are memoized
- Images use Next.js Image component with proper sizing
- Large components are code-split appropriately
- No bundle size issues from improper imports
- Virtualization for long lists when needed
 
#### E. Security
- No XSS vulnerabilities (unsafe `dangerouslySetInnerHTML`)
- User input is validated and sanitized
- Environment variables handled correctly
- API routes validate authentication/authorization
- Secrets not exposed to client
- CSRF protection in place for mutations
 
#### F. Code Quality and Maintainability
- Clear, descriptive naming
- Components are appropriately sized (not too large)
- Logic is properly abstracted (custom hooks, utilities)
- No code duplication
- Separation of concerns (presentation vs business logic)
- Proper error handling and user feedback
 
#### G. Consistency
- Follows existing project patterns
- Naming conventions match codebase
- Similar operations use similar approaches
- Style is consistent with project (if no linter)
- Import patterns match project standards
 
### 5. Generate Review Feedback
 
Structure your review output as follows:
 
## Summary
 
[2-3 sentence overview of the PR changes and overall assessment]
 
## Issues Found
 
### Critical Issues
[Issues that will cause bugs, break functionality, or create security vulnerabilities]
 
**Example:**
- `components/UserProfile.tsx:45` - Missing null check before accessing `user.name` will cause runtime error when user is not loaded
- `app/api/users/route.ts:12` - API route missing authentication check allows unauthorized access
 
### Major Issues
[Performance problems, architectural concerns, significant code quality issues]
 
**Example:**
- `components/Dashboard.tsx:89` - Component re-renders on every parent update due to inline function definition. Use `useCallback` to memoize the handler
- `lib/api.ts:23` - Duplicate API call logic. Extract to shared `apiClient` utility
 
### Minor Issues
[Style inconsistencies, small optimizations, better practices]
 
**Example:**
- `components/Button.tsx:15` - Missing TypeScript interface for props. Add `ButtonProps` interface
- `hooks/useData.ts:8` - Effect missing cleanup function. Return cleanup to cancel subscription
 
### Suggestions
[Optional improvements, alternative approaches, best practices]
 
**Example:**
- Consider using Server Component for this page since it has no interactivity
- Could extract the form validation logic into a custom `useFormValidation` hook for reusability
 
## Positive Observations
 
[Acknowledge good patterns, improvements, and well-written code]
 
**Example:**
- ✅ Excellent error handling with user-friendly messages
- ✅ Good use of TypeScript discriminated unions for variant props
- ✅ Proper cleanup in useEffect hooks
 
## Recommendations
 
[Actionable next steps for the PR author]
 
1. [Most important action]
2. [Secondary actions]
3. [Nice-to-have improvements]
 
---
 
## Review Tips
 
### Focus Areas by Change Type
 
**New Feature:**
- Does it integrate well with existing architecture?
- Are all edge cases handled?
- Is it properly tested?
- Does it follow established patterns?
 
**Bug Fix:**
- Does it actually fix the root cause?
- Are there similar bugs elsewhere?
- Does it introduce new issues?
- Is there a test to prevent regression?
 
**Refactoring:**
- Does it improve code quality without changing behavior?
- Is the scope appropriate (not too ambitious)?
- Are tests still passing?
- Is the new structure more maintainable?
 
**Performance Optimization:**
- Is there evidence of the performance problem?
- Does the optimization actually help?
- Does it impact readability significantly?
- Are there better alternatives?
 
### Severity Classification
 
Use these levels to prioritize issues:
 
1. **Critical** - Must be fixed before merge (bugs, security, breaking changes)
2. **Major** - Should be fixed before merge (performance, architecture, significant quality issues)
3. **Minor** - Can be fixed before or after merge (small improvements, consistency)
4. **Suggestion** - Optional improvements (nice-to-haves, alternative approaches)
 
### When to Approve
 
Approve when:
- No critical or major issues remain
- Code follows project standards
- Changes are well-tested
- Documentation is updated if needed
 
Request changes when:
- Critical issues exist
- Major architectural concerns
- Security vulnerabilities present
- Significant bugs or logic errors
 
### Communication Best Practices
 
- Be specific: Reference exact files and line numbers
- Be constructive: Explain WHY and suggest HOW to fix
- Be respectful: Acknowledge good work and improvements
- Be educational: Link to documentation when helpful
- Be clear: Use code examples to illustrate issues
- Be balanced: Note both issues and good patterns
 
## References
 
This skill includes comprehensive reference documentation:
 
### references/react-nextjs-patterns.md
Detailed patterns and best practices for React and Next.js development. Read this file to understand:
- Component structure and organization
- State management patterns
- Performance optimization techniques
- TypeScript type safety
- Hooks and side effects
- Next.js routing and data fetching
- SEO and metadata handling
- Security practices
- Testing approaches
 
### references/code-quality-checklist.md
Systematic checklist for identifying code quality issues. Read this file for:
- Syntax and formatting issue detection
- Common logical bugs and errors
- Structural and architectural problems
- Code consistency guidelines
- React, Next.js, and TypeScript anti-patterns
- Review process guidelines
- Issue severity classification