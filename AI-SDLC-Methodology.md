# AI SDLC Methodology — Complete Framework

## Philosophy

We build software with a **clear ownership chain**: Product, Tech, and AI each own specific stages. No overlap, no ambiguity.

### Core Principles

1. **Ownership chain** — Every stage has ONE owner (Product, Tech, or AI)
2. **Ticket movement = permission** — AI only works when humans move tickets into AI columns
3. **GitHub is the system of record** — ALL decisions logged on tickets
4. **Ask, don't assume** — Every agent asks questions on GitHub when unclear
5. **Stack-agnostic** — Same process, different `stack.yml` per project
6. **Contract-first development** — API schema first, then BE and FE build in parallel

### Repo Strategy

- **2 repos per project** (api, web) — no separate docs repo
- **1 public wiki repo** (this one) — shared knowledge across all projects
- **1 GitHub Projects board per project** — 12-column Kanban (Backlog through Done + Hotfix)

---

## The Kanban Board (12 Columns)

PRD lives in this Wiki (living document, not a task).
FRD enters the Kanban board — this is where execution begins.

| # | Column | Owner | Enters By | Exits By | AI Active? |
|---|--------|-------|-----------|----------|------------|
| 0 | Backlog | — | Issue created | Product moves | NO |
| 1 | FRD Draft | Product | Product moves | Product moves | ASSIST ONLY |
| 2 | FRD Tech Plan Review | AI | Product moves | AI moves | YES (generates exec plan) |
| 3 | Tech Plan Approved | Tech | AI moves | Tech moves | NO (waiting) |
| 4 | AI Development | AI | Tech moves | AI moves | YES (builds code) |
| 5 | Code Review | Tech | AI moves | Tech moves | NO (waiting) |
| 6 | Staging Ready | AI | Tech moves | AI moves | YES (deploys staging) |
| 7 | Staging Review | Product | AI moves | Product moves | NO (waiting) |
| 8 | Rework | AI | Product moves | AI moves | YES (applies changes) |
| 9 | Ready for Production | Tech | Product moves | Tech moves | NO (tech deploys) |
| 10 | Done | — | Tech moves | — | NO |
| — | Hotfix | Tech/AI | Tech creates | Tech moves | YES (bypasses to AI Dev) |

---

## The Rule: Ticket Movement = Permission

**AI CANNOT move a ticket INTO an AI-active column.**
Only HUMANS can give AI permission to work by moving tickets into AI columns.

**AI CAN move a ticket OUT of an AI-active column into a human-review column.**
This is the handoff — "I'm done, your turn."

### Invalid AI Moves

- Anything to FRD Draft (only Product)
- Anything to Tech Plan Approved (only Tech)
- Anything to AI Development (only Tech)
- Anything to Staging Review or Ready for Production (only Product)
- Anything to Done (only Tech)

### Valid AI Moves

- FRD Tech Plan Review to Tech Plan Approved (exec plan done)
- AI Development to Code Review (code done, PR ready)
- Staging Ready to Staging Review (staging deployed)
- Rework to Staging Review (rework applied)

---

## PRD Lifecycle (Wiki-based)

PRDs are **living documents**, not tasks. They don't belong on a Kanban board.

1. **AI drafts PRD** and pushes to this Wiki as a new page
2. **Product reviews/edits** directly on the Wiki page (version history = audit trail)
3. **Product creates FRD issue** and links to Wiki PRD URL. FRD enters Kanban at Backlog
4. **As features ship**, AI updates the PRD wiki page with what was actually built

### PRD vs FRD

| | PRD | FRD |
|---|-----|-----|
| **What** | Product Requirements Doc | Feature Requirements Doc |
| **Lives in** | Wiki (this repo) | GitHub Issue (project repo) |
| **Lifecycle** | Living — grows over months | Task — moves through Kanban |
| **Owner** | Product (AI assists) | Product creates, AI executes |
| **Relationship** | 1 PRD to many FRDs | 1 FRD to many sub-tasks |

---

## Document Chain

| Document | Created At | Created By | Lives In |
|----------|-----------|-----------|----------|
| PRD | Pre-board | AI/Product | GitHub Wiki (living document) |
| FRD | Stage 1 | Product | GitHub Issue (links to Wiki PRD) |
| Execution Plan | Stage 2 | AI | Sub-tasks under FRD issue |
| Tech DOs/DON'Ts | Stage 3 | Tech | Comments on FRD issue |
| PR Description | Stage 4 | AI | GitHub PR (linked to FRD) |
| Production Checklist | Stage 6 | AI | Comment on FRD issue |
| Rework Plan | Stage 8 | AI | Comment on FRD issue |
| Decision Log | All stages | Everyone | Comments on relevant issues |

### Relationships

```
PRD (Wiki) : FRD (Issue) = 1 : many
FRD : Execution Plan    = 1 : many (one per repo/scope)
FRD : PR                = 1 : many (one per repo)
```

---

## Implementation Lifecycle (Inside Stage 4 — AI Development)

Contract-first development — FE can start in parallel with BE.

```
4.1  API CONTRACT FIRST (types, payloads, response shapes)
     ├── OpenAPI schema updated
     └── TypeScript types generated
          │
     ┌────┴────┐
     │         │
4.2  BE        4.3  FE (starts immediately, parallel)
     Models         API client from schema
     Real API       Components from Figma
     Tasks          Screens + state
     │              Uses mock/typed responses until BE ready
     │         │
     └────┬────┘
          │
4.4  Tests (both sides)
4.5  Update GitHub + PR
4.6  Deployment prep
```

### Why Contract-First?

- FE team doesn't wait for BE to finish
- API shapes are agreed upfront — fewer integration surprises
- TypeScript types generated from OpenAPI = compile-time safety
- Mock responses use real types, so FE code works when BE ships

---

## Decision Logging Format

Every decision gets logged as a structured comment on the relevant ticket:

```
Decision: [Title]
Stage: [1-10] | Decided by: [Product/Tech/AI] | Date: YYYY-MM-DD
Context: [why this decision was needed]
Decision: [what was decided]
Alternatives: [what else was considered]
Impact: [what this affects]
References: [Figma, meeting notes, Slack, Fireflies links]
```

AI logs decisions automatically. Humans log decisions in comments.
External context (Fireflies, Slack) linked via References field.

---

## GitHub Labels

Applied to each project repo:

| Category | Labels |
|----------|--------|
| Workflow | `frd-review`, `frd-approved`, `ai-blocked`, `needs-discussion` |
| Scope | `scope:be`, `scope:fe-web`, `scope:fe-mobile`, `scope:infra` |
| Special | `hotfix`, `security-review` |
| Priority | `p0-critical`, `p1-high`, `p2-medium`, `p3-low` |

### Board Custom Fields

| Field | Options |
|-------|---------|
| Priority | P0 Critical, P1 High, P2 Medium, P3 Low |
| Owner | Product, Tech, AI |
| Scope | Backend, Frontend Web, Frontend Mobile, Full-Stack, Infra |

---

## Agents (22 Total)

### Template: Docs/Wiki (9 agents)

| Agent | What it does |
|-------|-------------|
| `@prd-writer` | Generates PRD wiki page from issue description |
| `@frd-writer` | Assists Product in writing FRD issue |
| `@execution-planner` | Generates sub-tasks from FRD |
| `@ticket-manager` | Updates GitHub Project board, labels, comments |
| `@decision-logger` | Logs structured decision comment on ticket |
| `@question-asker` | Posts question on ticket, adds `ai-blocked` label |
| `@prd-updater` | Updates Wiki PRD with what was actually built |
| `@adr-writer` | Creates ADR wiki page |
| `@onboarding-writer` | Generates onboarding wiki content |

### Template: API (7 agents)

| Agent | What it does |
|-------|-------------|
| `@api-contract` | Generates OpenAPI schema, types |
| `@model-builder` | Creates/updates Django models, migrations |
| `@api-builder` | Builds API endpoints from contract |
| `@task-builder` | Creates Celery/SQS tasks |
| `@test-writer-be` | Writes pytest test suite |
| `@deploy-planner` | Generates deployment strategy |
| `@hotfix-agent` | Emergency fix with minimal process |

### Template: Web/Mobile (6 agents)

| Agent | What it does |
|-------|-------------|
| `@component-builder` | Builds React components from Figma + contract |
| `@screen-builder` | Assembles screens with routing, state |
| `@state-manager` | Sets up React Query + Zustand + Hook Form |
| `@test-writer-fe` | Writes Jest/RTL test suite |
| `@mobile-adapter` | Adapts to React Native with NativeWind |
| `@a11y-checker` | Checks accessibility compliance |

---

## Stack Configuration (stack.yml)

Each repo has a `stack.yml` that agents read to know what tech to use:

```yaml
project:
  name: "Project Name"
  type: "web-app"  # web-app | mobile-app | api-only | full-stack

backend:
  language: python
  framework: django       # django | fastapi | express
  orm: django-orm         # django-orm | sqlalchemy | prisma
  db: postgresql
  cache: redis            # when needed
  queue: celery-sqs       # celery-sqs | celery-redis | bull
  auth: jwt

frontend:
  language: typescript
  framework: nextjs       # nextjs | react | vue
  styling: tailwind       # tailwind | styled-components
  state:
    server: react-query
    client: zustand
    form: react-hook-form
  mobile: react-native    # react-native | none
  mobile-styling: nativewind

infra:
  cloud: aws
  ci: github-actions
  container: docker
  deploy: ecs             # ecs | lambda | ec2
```

---

## Conflict Resolution Protocol

When Product and Tech disagree:

1. Both post positions as comments on the ticket
2. Ticket gets `needs-discussion` label
3. Sync meeting happens (logged via Fireflies link)
4. Decision logged using the Decision Log format
5. Winner's approach becomes the path forward
6. `needs-discussion` label removed

---

## Gap Analysis

| # | Gap | Solution |
|---|-----|----------|
| 1 | Hotfix bypasses quality gates | Hotfix column with retroactive docs |
| 2 | Ticket dependencies (FE blocked by BE) | AI posts blocker comments, `ai-blocked` label |
| 3 | Multi-PR coordination | FRD issue tracks all PRs via Linked PRs field |
| 4 | Conflict resolution | Structured protocol with `needs-discussion` label |
| 5 | Stale tickets | Agents flag tickets inactive more than 3 days |
| 6 | Security review | `security-review` label triggers extra review |
| 7 | QA beyond staging | Staging Review column is the QA gate |
| 8 | Docs drift from code | `@prd-updater` agent syncs wiki after each ship |
| 9 | Feature flags | Baked into execution plan, not afterthought |
| 10 | Rollback plan | Part of production checklist at Stage 6 |
| 11 | External context | References field links Fireflies, Slack |
| 12 | Knowledge accumulation | Wiki + MEMORY.md (Claude local learning) |
| 13 | New team member onboarding | Wiki onboarding pages + good-first-issue tickets |
| 14 | Metrics/velocity | GitHub Projects Insights + column cycle times |

---

## Phased Build Order

| Phase | What | Dependency |
|-------|------|-----------|
| 1 | CLAUDE.md, stack.yml, settings.json, .mcp.json | None |
| 2 | `@prd-writer`, `@ticket-manager`, `@question-asker` | Phase 1 |
| 3 | `@frd-writer`, `@execution-planner`, `@decision-logger` | Phase 2 |
| 4 | `@api-contract`, `@model-builder`, `@api-builder` | Phase 3 |
| 5 | `@component-builder`, `@screen-builder`, `@state-manager` | Phase 4 |
| 6 | `@test-writer-be`, `@test-writer-fe`, `@deploy-planner` | Phase 5 |
| 7 | `@hotfix-agent`, `@prd-updater`, `@mobile-adapter`, `@a11y-checker` | Phase 6 |

---

## Why Each Stage Exists

**PRD (Wiki)**: AI generates first draft, Product edits directly. Living document that grows with every feature. Not a task, not on the board. Like a Confluence page. Version history = audit trail.

**Stage 1 — FRD Draft**: Product owns because FRD = scope decisions. If AI writes FRD, AI decides scope. That's dangerous. Product knows business priority and v1 simplicity judgment. FRD links back to Wiki PRD for context.

**Stage 2 — Execution Plan**: The bridge nobody builds. Translates product language into engineering specifics. This is where 80% of project delays happen — the gap between what Product wants and what Tech builds. The execution plan closes it explicitly.

**Stage 3 — Tech Approval**: Guardrails. Tech knows things AI can't infer: "We tried microservices for this last year and it failed." Institutional knowledge captured here.

**Stage 4 — AI Development**: AI reads Wiki PRD + FRD + Exec Plan + Tech DOs/DON'Ts. Richest context any developer has ever had. By the time AI writes code, ambiguity is near zero.

**Stage 5 — Code Review**: Same person from Stage 3. They have context. Random reviewer would re-read everything. Same person = faster, better review.

**Stage 6 — Staging**: Production checklist generated HERE, not at deploy time. Gets reviewed by Product (Stage 7) and Tech (Stage 9) before production. Catches checklist errors early.

**Stage 7 — Staging Review**: 70% of features need rework. This isn't failure — it's how products get built. The framework embraces it.

**Stage 8 — Rework**: AI assesses scope first. "Move button left" is not the same as "add offline support." Prevents scope creep through the loop.

**Stage 9 — Production**: Human deploys. AI provides instructions. Security, compliance, and "a human should be watching" are why.

---

## Board Reference

- **Template Board**: [AI SDLC Pipeline](https://github.com/orgs/Gamyam-Info-Tech/projects/4)
- **Wiki**: [project-wiki](https://github.com/Gamyam-Info-Tech/project-wiki/wiki)
- **Org**: [Gamyam-Info-Tech](https://github.com/Gamyam-Info-Tech)

---

> _This framework is how future products are built. Every conversation logged. Every decision traceable. Every handoff explicit._
