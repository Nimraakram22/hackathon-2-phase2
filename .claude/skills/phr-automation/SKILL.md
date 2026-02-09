---
name: phr-automation
description: This skill should be used to create Prompt History Records (PHR) after completing any development task. Use when finishing implementation work, planning sessions, debugging, spec creation, or any multi-step workflow. Automates the tedious PHR creation process mandated by constitution.
---

# PHR Automation Skill

Automates creation of Prompt History Records (PHR) after every development interaction.

## Why This Skill Exists

From CLAUDE.md (mandatory):
> Record every user input verbatim in a Prompt History Record (PHR) after every user message.

PHR creation is tedious but critical for traceability. This skill automates the process.

## When to Use

**After completing:**
- Implementation work (code changes, new features)
- Planning/architecture discussions
- Debugging sessions
- Spec/task/plan creation
- Multi-step workflows
- Any significant development interaction

## Quick Reference

### Stage Detection

| Stage | Description | Route |
|-------|-------------|-------|
| `constitution` | Constitution changes | `history/prompts/constitution/` |
| `spec` | Feature specification | `history/prompts/<feature>/` |
| `plan` | Implementation planning | `history/prompts/<feature>/` |
| `tasks` | Task generation | `history/prompts/<feature>/` |
| `red` | Test writing (TDD) | `history/prompts/<feature>/` |
| `green` | Implementation | `history/prompts/<feature>/` |
| `refactor` | Code refactoring | `history/prompts/<feature>/` |
| `explainer` | Documentation/explanation | `history/prompts/<feature>/` |
| `misc` | Other feature work | `history/prompts/<feature>/` |
| `general` | Non-feature work | `history/prompts/general/` |

### File Naming Convention

```
<ID>-<slug>.<stage>.prompt.md

Examples:
0001-backend-spec-creation.spec.prompt.md
0002-auth-implementation-planning.plan.prompt.md
0003-auth-mvp-implementation.green.prompt.md
001-create-ui-ux-skill.general.prompt.md
```

## PHR Template

```yaml
---
id: "<ID>"
title: "<Title in 3-7 words>"
stage: <stage>
date: <YYYY-MM-DD>
surface: agent
model: <model-id>
feature: <feature-name or "none">
branch: <current-branch>
user: <username>
command: <command-used or description>
labels: ["label1", "label2", "label3"]
links:
  spec: <path-to-spec or null>
  ticket: <ticket-url or null>
  adr: <adr-path or null>
  pr: <pr-url or null>
files:
  - <file1>
  - <file2>
tests:
  - <test1 or "N/A - reason">
---

## Prompt

<Full user input verbatim - NEVER truncate>

## Response snapshot

<Concise summary of what was done - key deliverables, changes made>

## Outcome

- ✅ Impact: <what was achieved>
- 🧪 Tests: <tests run/added or N/A with reason>
- 📁 Files: <count and summary of files created/modified>
- 🔁 Next prompts: <suggested follow-up commands>
- 🧠 Reflection: <key insight or learning>

## Evaluation notes (flywheel)

- Failure modes observed: <any issues encountered>
- Graders run and results (PASS/FAIL): <validation results>
- Prompt variant (if applicable): <N/A>
- Next experiment (smallest change to try): <improvement idea>
```

## Automated PHR Creation Process

### Step 1: Detect Stage

Analyze the work just completed:
- Was it spec creation? → `spec`
- Was it planning/architecture? → `plan`
- Was it task generation? → `tasks`
- Was it code implementation? → `green`
- Was it test writing? → `red`
- Was it refactoring? → `refactor`
- Was it constitution update? → `constitution`
- Other project work? → `general`

### Step 2: Generate Title

Create 3-7 word title summarizing the work:
- "Backend Spec Creation"
- "Auth Implementation Planning"
- "Premium Frontend Redesign"
- "Create UI/UX Skill"

### Step 3: Determine Route

```
if stage == "constitution":
    route = "history/prompts/constitution/"
elif stage in ["spec", "plan", "tasks", "red", "green", "refactor", "explainer", "misc"]:
    route = f"history/prompts/{feature_name}/"
else:
    route = "history/prompts/general/"
```

### Step 4: Allocate ID

Check existing files in route directory and increment:
```
existing: 0001, 0002, 0003
next: 0004
```

### Step 5: Create File

Path: `{route}{ID}-{slug}.{stage}.prompt.md`

Example: `history/prompts/004-full-stack-auth/0003-auth-mvp-implementation.green.prompt.md`

### Step 6: Fill Template

Fill ALL fields:
- Capture exact user prompt (verbatim, not truncated)
- Summarize response accurately
- List all files created/modified
- Document tests run
- Add appropriate labels
- Link to related specs/plans

### Step 7: Validate

Check:
- [ ] No unresolved placeholders (`{{THIS}}`, `[THAT]`)
- [ ] Title matches front-matter
- [ ] Stage is valid
- [ ] Date is correct (YYYY-MM-DD)
- [ ] PROMPT_TEXT is complete (not truncated)
- [ ] File exists at expected path
- [ ] Path matches route

## Labels Reference

Common labels by category:

**Technology:**
`typescript`, `python`, `fastapi`, `nextjs`, `sqlmodel`, `neon-db`, `better-auth`, `gsap`

**Domain:**
`authentication`, `frontend`, `backend`, `database`, `api`, `ui-ux`, `animations`

**Activity:**
`implementation`, `planning`, `debugging`, `refactoring`, `documentation`, `research`

**Feature:**
`tasks`, `users`, `projects`, `tags`, `dashboard`, `auth-flow`

## Example PHRs

### Implementation PHR

```yaml
---
id: 0003
title: Auth MVP Implementation
stage: green
date: 2025-12-27
surface: agent
model: claude-sonnet-4-5-20250929
feature: 004-full-stack-auth
branch: 004-full-stack-auth
user: Habib
command: /sp.implement
labels: ["authentication", "better-auth", "jwt", "implementation", "mvp"]
links:
  spec: specs/004-full-stack-auth/spec.md
  ticket: null
  adr: null
  pr: null
files:
  - frontend/lib/auth.ts
  - frontend/lib/auth-client.ts
  - backend/app/core/security.py
tests:
  - N/A - MVP implementation, tests in Phase 12
---

## Prompt

/sp.implement

(Execute implementation plan for 004-full-stack-auth feature - MVP phases 1-8)

## Response snapshot

Implemented full-stack authentication MVP covering all P1 user stories (US1-US6):

**Phase 1: Setup (T001-T004)**
- Installed Better Auth and @better-fetch/fetch in frontend
- Installed PyJWT and cryptography in backend

[... rest of summary ...]

## Outcome

- ✅ Impact: Complete MVP authentication system ready for testing
- 🧪 Tests: Pending Phase 12 (T045-T047)
- 📁 Files: 27 files created/modified
- 🔁 Next prompts: Run `npx @better-auth/cli migrate` after setting up .env.local
- 🧠 Reflection: Implementation followed task plan precisely; all P1 stories completed

## Evaluation notes (flywheel)

- Failure modes observed: None - all phases completed successfully
- Graders run and results (PASS/FAIL): Manual verification pending
- Prompt variant (if applicable): N/A
- Next experiment: Test complete auth flow end-to-end
```

### Planning PHR

```yaml
---
id: 0001
title: Auth Implementation Planning
stage: plan
date: 2025-12-27
surface: agent
model: claude-sonnet-4-5-20250929
feature: 004-full-stack-auth
branch: 004-full-stack-auth
user: Habib
command: /sp.plan
labels: ["authentication", "better-auth", "jwt", "jwks", "full-stack"]
links:
  spec: specs/004-full-stack-auth/spec.md
files:
  - specs/004-full-stack-auth/plan.md
  - specs/004-full-stack-auth/research.md
  - specs/004-full-stack-auth/data-model.md
tests:
  - N/A - planning phase
---
```

### General PHR (Non-Feature)

```yaml
---
id: 001
title: Create UI/UX skill
stage: general
date: 2024-12-23
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: master
user: Habib
command: skill creation
labels: ["skills", "ui", "ux", "shadcn", "aceternity"]
links:
  spec: null
files:
  - .claude/skills/ui-ux/SKILL.md
tests: []
---
```

## Output

When using this skill, I will:

1. Detect the stage based on work completed
2. Generate appropriate title (3-7 words)
3. Determine correct route (constitution/feature/general)
4. Find next available ID
5. Create PHR file with all fields populated
6. Capture exact user prompt (verbatim)
7. Summarize response with key deliverables
8. List all files and tests
9. Validate no placeholders remain
10. Confirm file location

**Goal**: Zero-friction PHR creation - complete traceability with minimal manual effort.
