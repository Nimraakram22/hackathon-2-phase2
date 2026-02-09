---
name: spec-to-implementation
description: This skill should be used when following the Spec-Driven Development (SDD) workflow. Use when creating features from scratch, following the specify-plan-tasks-implement cycle, or when you need guidance on SDD phases. Automates the tedious multi-phase development workflow.
---

# Spec-to-Implementation Skill

Complete Spec-Driven Development (SDD) workflow automation from feature idea to working code.

## Why This Skill Exists

From the constitution (NON-NEGOTIABLE):
> All features MUST follow the Spec-Driven Development (SDD) workflow:
> 1. Specify → 2. Plan → 3. Tasks → 4. Implement → 5. Record

This skill ensures consistent SDD execution across all features.

## When to Use

**Use when:**
- Starting a new feature from scratch
- Need guidance on next SDD phase
- Creating spec.md, plan.md, or tasks.md
- Implementing from tasks
- Following the full development lifecycle

## SDD Workflow Overview

```
Feature Idea
    ↓
┌─────────────────────────────────────────────────────────┐
│  Phase 1: SPECIFY (/sp.specify)                         │
│  - Create spec.md with user stories                     │
│  - Define acceptance criteria                           │
│  - Identify edge cases                                  │
│  Output: specs/<feature>/spec.md                        │
└─────────────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────────────┐
│  Phase 2: PLAN (/sp.plan)                               │
│  - Context7 research for all technologies               │
│  - Architecture decisions                               │
│  - Data models and API contracts                        │
│  Output: specs/<feature>/plan.md, research.md,          │
│          data-model.md, quickstart.md                   │
└─────────────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────────────┐
│  Phase 3: TASKS (/sp.tasks)                             │
│  - Break plan into actionable tasks                     │
│  - Dependency ordering                                  │
│  - Organize by user story/phase                         │
│  Output: specs/<feature>/tasks.md                       │
└─────────────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────────────┐
│  Phase 4: IMPLEMENT (/sp.implement)                     │
│  - Execute tasks in order                               │
│  - TDD: red → green → refactor                          │
│  - Constitution compliance                              │
│  Output: Working code, tests                            │
└─────────────────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────────────────┐
│  Phase 5: RECORD (/sp.phr)                              │
│  - Create PHR for each phase                            │
│  - Document decisions and outcomes                      │
│  Output: history/prompts/<feature>/*.prompt.md          │
└─────────────────────────────────────────────────────────┘
```

## Phase 1: Specify

### Command
```
/sp.specify
```

### Inputs Required
- Feature description (natural language)
- User context/personas
- Priority level

### Outputs
```
specs/<feature>/
├── spec.md              # Feature specification
└── checklists/
    └── requirements.md  # Quality checklist
```

### spec.md Template

```markdown
# Feature: [Feature Name]

## Overview
[Brief description of the feature]

## User Stories

### US1: [Story Title] (P1)
**As a** [user type]
**I want** [capability]
**So that** [benefit]

**Acceptance Criteria:**
- [ ] AC1: [specific, testable criterion]
- [ ] AC2: [specific, testable criterion]

**Edge Cases:**
- EC1: [edge case and expected behavior]

### US2: [Story Title] (P2)
[...]

## Functional Requirements

### [Domain] Requirements
| ID | Requirement | Priority | User Story |
|----|-------------|----------|------------|
| FR-001 | [requirement] | P1 | US1 |

## Non-Functional Requirements
- Performance: [requirements]
- Security: [requirements]
- Accessibility: [requirements]

## Success Criteria
1. [Measurable success metric]
2. [Measurable success metric]

## Assumptions
- [Assumption 1]
- [Assumption 2]

## Out of Scope
- [Explicitly excluded item]
```

## Phase 2: Plan

### Command
```
/sp.plan
```

### Prerequisites
- spec.md exists and is approved
- Context7 MCP available for research

### Outputs
```
specs/<feature>/
├── plan.md           # Implementation architecture
├── research.md       # Context7 findings
├── data-model.md     # Entity definitions
├── quickstart.md     # Setup instructions
└── contracts/        # API contracts (if applicable)
    ├── openapi.yaml
    └── types.ts
```

### plan.md Template

```markdown
# Implementation Plan: [Feature Name]

## Technical Context

### Technologies
- [Technology 1]: [version, purpose]
- [Technology 2]: [version, purpose]

### Context7 Research Summary
- [Key finding 1]
- [Key finding 2]

## Architecture

### Component Overview
```
[ASCII diagram or description]
```

### Project Structure
```
project/
├── [new directories/files]
```

## Implementation Phases

### Phase 1: [Phase Name]
**Goal:** [What this phase accomplishes]
**Dependencies:** None | [Phase X]

**Tasks:**
- T001: [Task description]
- T002: [Task description]

### Phase 2: [Phase Name]
[...]

## API Contracts
[If applicable, reference contracts/ directory]

## Data Model
[Reference data-model.md]

## Risk Mitigation
| Risk | Mitigation |
|------|------------|
| [Risk 1] | [Strategy] |

## Constitution Check
- [ ] Type Safety: [how enforced]
- [ ] Context7 Research: [completed]
- [ ] Better Auth: [if applicable]
- [ ] Full-Stack Type Consistency: [how maintained]
```

## Phase 3: Tasks

### Command
```
/sp.tasks
```

### Prerequisites
- plan.md exists and is approved
- Architecture decisions finalized

### Outputs
```
specs/<feature>/
└── tasks.md          # Actionable task list
```

### tasks.md Template

```markdown
# Implementation Tasks: [Feature Name]

## Task Summary
- Total Tasks: [count]
- Phases: [count]
- Estimated Effort: [if applicable]

## Dependency Graph
```
T001 → T002 → T003
           ↘ T004 → T005
```

## Phase 1: [Phase Name]

### T001: [Task Title]
**File:** `path/to/file.ts`
**Type:** Create | Modify | Delete
**Dependencies:** None | T00X

**Description:**
[What needs to be done]

**Acceptance Criteria:**
- [ ] [Specific criterion]
- [ ] [Specific criterion]

**Test Cases:**
- TC001: [Test description] → Expected: [result]

### T002: [Task Title]
[...]

## Phase 2: [Phase Name]
[...]

## Notes
- [Important consideration]
- [Constraint or assumption]
```

## Phase 4: Implement

### Command
```
/sp.implement
```

### Prerequisites
- tasks.md exists
- Development environment ready
- Dependencies installed

### Process

```markdown
For each task in tasks.md:
1. Read task requirements
2. If test-required:
   a. Write failing test (RED)
   b. Implement to pass (GREEN)
   c. Refactor if needed
3. If no test:
   a. Implement directly
   b. Manual verification
4. Mark task complete
5. Move to next task
```

### Implementation Tracking

```markdown
## Progress

### Phase 1: [Name] - IN PROGRESS
- [x] T001: [Title] - COMPLETE
- [x] T002: [Title] - COMPLETE
- [ ] T003: [Title] - IN PROGRESS
- [ ] T004: [Title] - PENDING

### Phase 2: [Name] - PENDING
[...]
```

## Phase 5: Record

### Command
```
/sp.phr
```

### Create PHR for Each Phase

After completing each SDD phase, create a PHR:

```
history/prompts/<feature>/
├── 0001-<feature>-spec-creation.spec.prompt.md
├── 0002-<feature>-plan-creation.plan.prompt.md
├── 0003-<feature>-task-generation.tasks.prompt.md
├── 0004-<feature>-phase1-implementation.green.prompt.md
├── 0005-<feature>-phase2-implementation.green.prompt.md
└── [...]
```

## SDD Checklist

### Before Specify
- [ ] Feature idea is clear
- [ ] User personas identified
- [ ] Scope boundaries known

### Before Plan
- [ ] spec.md approved
- [ ] Context7 MCP available
- [ ] All technologies identified

### Before Tasks
- [ ] plan.md approved
- [ ] Architecture decisions final
- [ ] Data model defined

### Before Implement
- [ ] tasks.md complete
- [ ] Dependencies installed
- [ ] Environment configured
- [ ] Branch created

### After Implementation
- [ ] All tasks complete
- [ ] Tests pass
- [ ] Constitution compliance verified
- [ ] PHRs created
- [ ] PR ready

## Quick Commands Reference

| Phase | Command | Input | Output |
|-------|---------|-------|--------|
| Specify | `/sp.specify` | Feature description | spec.md |
| Clarify | `/sp.clarify` | spec.md | Updated spec.md |
| Plan | `/sp.plan` | spec.md | plan.md, research.md |
| Tasks | `/sp.tasks` | plan.md | tasks.md |
| Analyze | `/sp.analyze` | All artifacts | Consistency report |
| Implement | `/sp.implement` | tasks.md | Working code |
| PHR | `/sp.phr` | Session | PHR file |
| ADR | `/sp.adr` | Decision | ADR file |

## Example Feature Workflow

```bash
# 1. Create feature branch
git checkout -b 006-new-feature

# 2. Specify
/sp.specify "Add task priority filtering to dashboard"

# 3. Clarify (if needed)
/sp.clarify

# 4. Plan
/sp.plan

# 5. Generate tasks
/sp.tasks

# 6. Analyze artifacts
/sp.analyze

# 7. Implement
/sp.implement

# 8. Create PHR (auto or manual)
/sp.phr --stage green

# 9. Commit and PR
/sp.git.commit_pr
```

## Output

When using this skill, I will:

1. Identify current SDD phase
2. Guide through phase-specific activities
3. Generate appropriate artifacts
4. Ensure constitution compliance
5. Trigger Context7 research (via context7-research skill)
6. Create PHRs (via phr-automation skill)
7. Track progress through all phases

**Goal**: Consistent, traceable feature development from idea to working code.
