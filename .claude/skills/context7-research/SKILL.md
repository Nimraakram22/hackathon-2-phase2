---
name: context7-research
description: This skill should be used BEFORE implementing any technology, framework, or library. It enforces the Context7 MCP mandate to fetch latest official documentation. Use when starting implementation, adding dependencies, or making architectural decisions about Next.js, FastAPI, SQLModel, Better Auth, Neon DB, GSAP, or any external technology.
---

# Context7 Research Skill

Mandatory documentation research workflow using Context7 MCP before any implementation.

## Why This Skill Exists

From the constitution (NON-NEGOTIABLE):
> Before implementing ANY technology or framework, developers MUST use the Context7 MCP server to fetch and review the latest official documentation.

This skill ensures you never "blind fly" - every implementation decision is backed by current documentation.

## When to Use

**ALWAYS use before:**
- Installing a new package/dependency
- Implementing a new feature using external libraries
- Making architectural decisions
- Writing API integrations
- Configuring framework-specific patterns
- Debugging framework-specific issues

## Quick Start

```
1. Identify the technology/library you need to use
2. Query Context7 MCP for documentation
3. Extract relevant patterns, APIs, and best practices
4. Document findings in research.md (if planning) or inline comments
5. Implement according to official docs, NOT assumptions
```

## Context7 Query Patterns

### For Framework Documentation

```
Query: "Next.js app router server components patterns"
Query: "FastAPI dependency injection async patterns"
Query: "SQLModel relationships cascade delete"
Query: "Better Auth middleware session management"
Query: "Neon DB connection pooling Python"
```

### For Library APIs

```
Query: "GSAP ScrollTrigger pin animation"
Query: "Pydantic model validators v2"
Query: "React hook form validation patterns"
Query: "Tanstack query mutation invalidation"
```

### For Integration Patterns

```
Query: "Better Auth Next.js middleware integration"
Query: "SQLModel FastAPI async session"
Query: "GSAP React useGSAP hook"
```

## Research Documentation Template

When doing planning phases, document Context7 findings:

```markdown
## Research: [Technology/Library Name]

### Source
- Context7 MCP query: "[your query]"
- Documentation version: [version if known]

### Key Findings

1. **Pattern/API 1**
   - Description: [what it does]
   - Usage: [code example]
   - Gotchas: [common pitfalls]

2. **Pattern/API 2**
   - Description: [what it does]
   - Usage: [code example]
   - Gotchas: [common pitfalls]

### Implementation Decision
Based on Context7 research, we will use [chosen approach] because [rationale].

### Code Example from Docs
```[language]
// Official documentation example
[code]
```
```

## Common Research Scenarios

### Scenario 1: Adding New Dependency

```markdown
BEFORE: npm install some-package
REQUIRED:
1. Context7: "[package-name] documentation getting started"
2. Context7: "[package-name] TypeScript types"
3. Context7: "[package-name] [your use case]"
THEN: Install and implement
```

### Scenario 2: Implementing Framework Feature

```markdown
BEFORE: Writing Next.js API route
REQUIRED:
1. Context7: "Next.js app router API routes patterns 2024"
2. Context7: "Next.js route handlers request response"
3. Context7: "Next.js API route error handling"
THEN: Implement following discovered patterns
```

### Scenario 3: Database Operations

```markdown
BEFORE: Writing SQLModel queries
REQUIRED:
1. Context7: "SQLModel async session FastAPI"
2. Context7: "SQLModel relationships one-to-many"
3. Context7: "SQLModel select query filters"
THEN: Implement with proper async patterns
```

### Scenario 4: Authentication Integration

```markdown
BEFORE: Adding Better Auth
REQUIRED:
1. Context7: "Better Auth Next.js setup"
2. Context7: "Better Auth session cookies"
3. Context7: "Better Auth middleware protected routes"
4. Context7: "Better Auth JWT verification backend"
THEN: Implement auth flow
```

## Integration with SDD Workflow

### During /sp.specify

```markdown
## Research Required
- [ ] Context7: [technology 1] - [what to look up]
- [ ] Context7: [technology 2] - [what to look up]
```

### During /sp.plan

```markdown
## Technical Context (from Context7)

### [Technology Name]
- Query: "[Context7 query used]"
- Key patterns: [list patterns]
- Code examples: [relevant snippets]
```

### During /sp.implement

```markdown
// Implementation based on Context7 research
// Query: "[query used]"
// Pattern: [pattern name from docs]
[implementation code]
```

## Anti-Patterns (Do NOT Do)

1. **Assuming API signatures** - Always verify with Context7
2. **Using outdated patterns** - Libraries evolve; query for current version
3. **Skipping research for "familiar" tech** - Even familiar tech has updates
4. **Copying from Stack Overflow without verification** - Verify with official docs
5. **Implementing before researching** - Research first, code second

## Checklist Before Implementation

```markdown
- [ ] Identified all external technologies used
- [ ] Queried Context7 for each technology
- [ ] Documented key findings
- [ ] Identified official patterns to follow
- [ ] Noted any gotchas or breaking changes
- [ ] Updated research.md (if in planning phase)
- [ ] Ready to implement with confidence
```

## Example PHR Research Section

From actual project PHRs:

```markdown
**Research Conducted (per Constitution mandate):**
- Context7 MCP used for SQLModel documentation (relationships, async patterns)
- Context7 MCP used for Neon DB documentation (connection pooling, Python integration)
- Context7 MCP used for FastAPI documentation (dependency injection, SQLModel integration)
- Context7 MCP used for Better Auth patterns (middleware, cookie helpers)
```

## Output

When using this skill, I will:

1. Ask what technology/framework you're about to use
2. Query Context7 MCP for current documentation
3. Extract relevant patterns and code examples
4. Document findings in appropriate format
5. Provide implementation guidance based on official docs
6. Flag any gotchas or version-specific considerations

**Goal**: Zero "blind flying" - every implementation backed by current official documentation.
