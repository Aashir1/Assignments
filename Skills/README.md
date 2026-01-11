# Claude Code Skills

A collection of custom skills for Claude Code that enhance development workflows for React and Next.js projects.

## Skills Overview

### 1. Next.js & React Frontend Development

A comprehensive frontend development skill for building production-grade Next.js applications with TypeScript using the App Router (Next.js 13+).

**Key Features:**
- Server-first component architecture
- Strict TypeScript with no `any` types
- Component patterns (Server/Client Components, composition)
- Data fetching strategies (SSG, SSR, ISR)
- State management (local, context, URL state)
- Form handling with Server Actions
- Performance optimization patterns

**Demo Video:**

[![FE Skill Demo](https://img.youtube.com/vi/IXchj7Jnz1I/0.jpg)](https://youtu.be/IXchj7Jnz1I)

[Watch Frontend Skill Demo](https://youtu.be/IXchj7Jnz1I)

---

### 2. Commit Creator

Generate clear, concise commit messages from code changes and streamline the commit workflow.

**Key Features:**
- Analyzes staged and unstaged changes
- Follows conventional commit format (`feat:`, `fix:`, `refactor:`, etc.)
- Matches existing commit style in the repository
- Handles multiple logical changes with split commit suggestions
- Safety checks for sensitive data and large files

**Demo Video:**

[![Commit Creator Skill](https://img.youtube.com/vi/9B_r8taYi8c/0.jpg)](https://youtu.be/9B_r8taYi8c)

[Watch Commit Creator Demo](https://youtu.be/9B_r8taYi8c)

---

### 3. PR Reviewer

Comprehensive pull request review for React and Next.js projects. Identifies syntax errors, logical bugs, structural issues, and ensures code quality.

**Key Features:**
- Systematic review across multiple dimensions:
  - Syntax and Type Safety
  - Logical Correctness
  - React/Next.js Best Practices
  - Performance
  - Security
  - Code Quality and Maintainability
  - Consistency
- Structured feedback with severity classification (Critical, Major, Minor, Suggestions)
- Reference documentation for React/Next.js patterns and code quality checklists

**Demo Video:**

[![PR Reviewer Skill](https://img.youtube.com/vi/kQlNLPA6nWM/0.jpg)](https://youtu.be/kQlNLPA6nWM)

[Watch PR Reviewer Demo](https://youtu.be/kQlNLPA6nWM)

---

## Installation

These skills are located in the `.claude/skills/` directory and are automatically available when using Claude Code in this project.

## Usage

Simply trigger the skills using natural language:

- **Frontend Development:** "Create a new component", "Add a page", "Build a form"
- **Commit Creator:** "Commit changes", "Create commit", "Make a commit"
- **PR Reviewer:** "Review this PR", "Review PR #123"

## License

MIT
