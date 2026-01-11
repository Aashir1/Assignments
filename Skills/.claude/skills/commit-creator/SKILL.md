---
name: commit-creator
description: Create concise, descriptive git commit messages by analyzing code changes. Use when the user wants to commit changes, create a commit message, review staged changes, or prepare a commit. Trigger with 'commit changes', 'create commit', 'commit this', 'make a commit', or 'prepare commit message'.
---

# Commit Creator

Generate clear, concise commit messages from code changes and guide the commit workflow.

## Workflow

### Step 1: Analyze Changes

Gather context about what changed:

```bash
# Check current status
git status

# View staged changes (if any)
git diff --cached

# View unstaged changes
git diff

# If comparing to a specific branch
git diff <branch>...HEAD

# Get recent commit style for consistency
git log --oneline -5
```

### Step 2: Understand the Changes

Categorize the changes:

| Type | Prefix | When to Use |
|------|--------|-------------|
| Feature | `feat:` | New functionality |
| Fix | `fix:` | Bug fixes |
| Refactor | `refactor:` | Code restructuring without behavior change |
| Style | `style:` | Formatting, whitespace, missing semicolons |
| Docs | `docs:` | Documentation only |
| Test | `test:` | Adding or updating tests |
| Chore | `chore:` | Build, config, dependencies |
| Perf | `perf:` | Performance improvements |

### Step 3: Generate Commit Message

**Format:**
```
<type>: <short description>

[optional body with more details]
```

**Rules:**
- Subject line: max 50 characters, imperative mood ("add" not "added")
- No period at end of subject
- Body: wrap at 72 characters, explain "what" and "why"

**Good examples:**
```
feat: add user authentication endpoint
fix: resolve null pointer in payment processing
refactor: extract validation logic to separate module
docs: update API usage examples
chore: upgrade React to v19
```

**Bad examples:**
```
Updated stuff          # Too vague
Fixed the bug.         # No context, has period
Add new feature for handling user authentication requests  # Too long
```

### Step 4: Stage and Commit

If changes are not staged, stage them first:

```bash
# Stage specific files
git add <files>

# Or stage all changes
git add -A
```

Create the commit:

```bash
git commit -m "<type>: <description>"
```

For multi-line messages:
```bash
git commit -m "<type>: <description>" -m "<body>"
```

### Step 5: Offer to Push

After successful commit, ask the user:

> "Commit created. Would you like to push to `<current-branch>`?"

If yes:
```bash
git push origin <branch>
```

If the branch has no upstream:
```bash
git push -u origin <branch>
```

## Decision Tree

```
User requests commit
        │
        ▼
┌───────────────────┐
│ Check git status  │
└───────────────────┘
        │
        ▼
┌───────────────────┐     No changes
│ Any changes?      │──────────────────► Inform user: "No changes to commit"
└───────────────────┘
        │ Yes
        ▼
┌───────────────────┐     Not staged
│ Changes staged?   │──────────────────► Ask: "Stage all changes?" or list files
└───────────────────┘
        │ Staged
        ▼
┌───────────────────┐
│ Analyze diff      │
│ Categorize type   │
│ Generate message  │
└───────────────────┘
        │
        ▼
┌───────────────────┐
│ Present message   │
│ Ask confirmation  │
└───────────────────┘
        │ Confirmed
        ▼
┌───────────────────┐
│ Create commit     │
└───────────────────┘
        │
        ▼
┌───────────────────┐
│ Ask: Push now?    │
└───────────────────┘
        │
   Yes / No
        │
        ▼
   Done
```

## Comparing to a Branch

When user specifies a branch to compare against:

```bash
# See all commits since branching from main
git log main..HEAD --oneline

# See combined diff
git diff main...HEAD

# See changed files
git diff main...HEAD --name-only
```

Generate a message that summarizes all changes since diverging from that branch.

## Multiple Logical Changes

If changes contain multiple unrelated modifications:

1. Suggest splitting into separate commits
2. Help stage files for first logical change
3. Create first commit
4. Repeat for remaining changes

Example interaction:
> "I see changes to both authentication and the payment module. Would you like to split these into separate commits for cleaner history?"

## Safety Checks

Before committing, verify:

- [ ] No sensitive data (API keys, passwords, `.env` files)
- [ ] No large binary files accidentally staged
- [ ] No `node_modules`, build artifacts, or generated files

If detected, warn the user before proceeding.
