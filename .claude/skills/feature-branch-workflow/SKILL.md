---
name: feature-branch-workflow
description: This skill should be used when creating feature branches, making commits, creating pull requests, or merging branches. Use when starting new features, finishing implementations, or managing the git workflow. Automates the tedious branch-commit-PR cycle following project conventions.
---

# Feature Branch Workflow Skill

Streamlined Git workflow for feature development following project conventions.

## Why This Skill Exists

From project history, every feature follows the same pattern:
- 001-frontend-implementation
- 002-engaging-landing-pages
- 003-backend-implementation
- 004-full-stack-auth
- 005-frontend-redesign

This skill standardizes the branch → commit → PR → merge cycle.

## When to Use

**Use when:**
- Starting a new feature
- Making commits during implementation
- Creating pull requests
- Merging completed features
- Managing branch lifecycle

## Quick Reference

### Branch Naming Convention

```
<number>-<feature-name>

Examples:
001-frontend-implementation
002-engaging-landing-pages
003-backend-implementation
004-full-stack-auth
005-frontend-redesign
006-new-feature
```

### Workflow Commands

```bash
# Start new feature
git checkout -b 006-feature-name

# Check status
git status

# Stage changes
git add .

# Commit (conventional)
git commit -m "feat(scope): description"

# Push to remote
git push -u origin 006-feature-name

# Create PR
gh pr create --title "Feature: Name" --body "..."

# Merge to main
git checkout main
git merge 006-feature-name

# Clean up
git branch -d 006-feature-name
```

## Starting a New Feature

### Step 1: Determine Feature Number

Check existing branches:
```bash
git branch -a | grep -E "^\s*[0-9]+"
```

Next number is highest + 1.

### Step 2: Create Branch

```bash
# Format: <3-digit-number>-<kebab-case-name>
git checkout main
git pull origin main
git checkout -b 006-feature-name
```

### Step 3: Initialize Feature Structure

```bash
# Create specs directory
mkdir -p specs/006-feature-name/checklists

# Create initial files
touch specs/006-feature-name/spec.md
touch specs/006-feature-name/checklists/requirements.md
```

### Step 4: First Commit

```bash
git add specs/006-feature-name/
git commit -m "chore(006): initialize feature structure"
git push -u origin 006-feature-name
```

## Commit Conventions

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

| Type | Description | Example |
|------|-------------|---------|
| `feat` | New feature | `feat(tasks): add priority filtering` |
| `fix` | Bug fix | `fix(auth): resolve session timeout` |
| `docs` | Documentation | `docs(readme): update setup instructions` |
| `style` | Formatting | `style(dashboard): fix indentation` |
| `refactor` | Code change | `refactor(api): extract validation` |
| `perf` | Performance | `perf(queries): add database indexes` |
| `test` | Testing | `test(auth): add login flow tests` |
| `chore` | Maintenance | `chore(deps): update dependencies` |

### Scope Examples

- Feature number: `feat(006): add new feature`
- Component: `fix(dashboard): resolve rendering issue`
- Domain: `feat(auth): implement logout`
- File: `refactor(config): simplify settings`

### Subject Guidelines

- Imperative mood: "add" not "added" or "adds"
- No period at end
- Max 50 characters
- Lowercase

### Examples

```bash
# Feature commit
git commit -m "feat(006-tasks): add priority filtering to dashboard

- Added filter buttons for Critical, High, Medium, Low
- Added filter state management with useState
- Added clear filters functionality

Implements US1 from spec.md"

# Fix commit
git commit -m "fix(auth): resolve session expiration on page refresh

Session was not persisting after refresh due to missing
cookie configuration in Better Auth setup.

Fixes #123"

# Chore commit
git commit -m "chore(deps): update gsap to v3.14.2"
```

## Making Commits During Implementation

### Atomic Commits

One logical change per commit:

```bash
# Good - atomic commits
git commit -m "feat(006): add TaskFilter component"
git commit -m "feat(006): integrate filter with Dashboard"
git commit -m "test(006): add filter component tests"

# Bad - too large
git commit -m "feat(006): add filtering feature with tests"
```

### Commit Frequency

```markdown
Commit after:
- [ ] Completing a task from tasks.md
- [ ] Passing tests
- [ ] Reaching a stable state
- [ ] Before context switching
- [ ] At end of work session
```

### Work-in-Progress Commits

```bash
# Save work in progress
git commit -m "wip(006): partial task filter implementation"

# Later, squash WIP commits before PR
git rebase -i HEAD~3  # squash last 3 commits
```

## Creating Pull Requests

### Prerequisites

```markdown
- [ ] All tasks complete
- [ ] Tests pass
- [ ] Lint passes
- [ ] Type check passes
- [ ] Branch is up-to-date with main
```

### Update Branch

```bash
git checkout main
git pull origin main
git checkout 006-feature-name
git rebase main
# Resolve any conflicts
git push -f origin 006-feature-name  # Only if rebased
```

### Create PR with GitHub CLI

```bash
gh pr create \
  --title "Feature: [Name] (006)" \
  --body "$(cat <<'EOF'
## Summary

Brief description of what this feature adds.

## Changes

- Added [component/feature 1]
- Updated [component/feature 2]
- Fixed [issue]

## User Stories Implemented

- [x] US1: [Story title]
- [x] US2: [Story title]

## Testing

- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

## Screenshots (if UI changes)

[Add screenshots here]

## Checklist

- [ ] Code follows project conventions
- [ ] Tests added for new functionality
- [ ] Documentation updated
- [ ] PHRs created
- [ ] No breaking changes

## Related

- Spec: `specs/006-feature-name/spec.md`
- Plan: `specs/006-feature-name/plan.md`
- Tasks: `specs/006-feature-name/tasks.md`
EOF
)"
```

### PR Template

```markdown
## Summary

[1-2 sentences describing the feature]

## Changes

- [Change 1]
- [Change 2]
- [Change 3]

## User Stories

- [x] US1: [Title] (P1)
- [x] US2: [Title] (P2)
- [ ] US3: [Title] (P3) - deferred

## Test Plan

- [ ] [Test scenario 1]
- [ ] [Test scenario 2]
- [ ] [Test scenario 3]

## Screenshots

[If applicable]

## Checklist

- [ ] Code follows TypeScript strict mode
- [ ] No `any` types
- [ ] Tests added
- [ ] Lint passes
- [ ] Build succeeds
- [ ] PHRs created

## Related Links

- Spec: specs/006-feature-name/spec.md
- Plan: specs/006-feature-name/plan.md
```

## Merging Features

### Merge Strategy

Use merge commits for feature branches (preserves history):

```bash
git checkout main
git pull origin main
git merge --no-ff 006-feature-name -m "Merge branch '006-feature-name' into main"
git push origin main
```

### After Merge

```bash
# Delete local branch
git branch -d 006-feature-name

# Delete remote branch
git push origin --delete 006-feature-name

# Clean up
git fetch --prune
```

## Branch Management

### View Branches

```bash
# Local branches
git branch

# Remote branches
git branch -r

# All branches
git branch -a

# Feature branches only
git branch -a | grep -E "[0-9]{3}-"
```

### Clean Up Old Branches

```bash
# Remove merged branches
git branch --merged | grep -v main | xargs git branch -d

# Remove stale remote tracking
git fetch --prune
```

### Switch Between Branches

```bash
# Switch to existing branch
git checkout 005-frontend-redesign

# Switch back to main
git checkout main

# Create and switch
git checkout -b 007-new-feature
```

## Handling Conflicts

### During Rebase

```bash
git rebase main

# If conflicts:
# 1. Fix conflicts in files
# 2. Stage resolved files
git add <resolved-files>

# 3. Continue rebase
git rebase --continue

# Or abort
git rebase --abort
```

### During Merge

```bash
git merge main

# If conflicts:
# 1. Fix conflicts in files
# 2. Stage resolved files
git add <resolved-files>

# 3. Complete merge
git commit -m "Merge main into 006-feature-name"
```

## Git Workflow Checklist

### Starting Feature

```markdown
- [ ] Identify next feature number
- [ ] Create branch from updated main
- [ ] Push branch to remote
- [ ] Create specs directory structure
- [ ] Initial commit
```

### During Development

```markdown
- [ ] Commit atomically (one change per commit)
- [ ] Use conventional commit messages
- [ ] Push regularly
- [ ] Keep branch updated with main
```

### Before PR

```markdown
- [ ] All tasks complete
- [ ] Tests pass
- [ ] Lint passes
- [ ] Build succeeds
- [ ] Branch rebased on main
- [ ] Conflicts resolved
- [ ] PHRs created
```

### After PR Merge

```markdown
- [ ] Delete local branch
- [ ] Delete remote branch
- [ ] Fetch and prune
- [ ] Update local main
```

## Quick Commands

| Action | Command |
|--------|---------|
| New branch | `git checkout -b 006-name` |
| Stage all | `git add .` |
| Commit | `git commit -m "type(scope): message"` |
| Push | `git push -u origin 006-name` |
| Create PR | `gh pr create` |
| Merge | `git merge --no-ff 006-name` |
| Delete branch | `git branch -d 006-name` |
| Update main | `git checkout main && git pull` |
| Rebase | `git rebase main` |

## Output

When using this skill, I will:

1. Determine appropriate branch name
2. Generate conventional commit messages
3. Create PR with proper template
4. Guide through merge process
5. Handle conflict resolution
6. Clean up after merge
7. Maintain branch naming consistency

**Goal**: Zero-friction Git workflow - from feature start to merged PR.
