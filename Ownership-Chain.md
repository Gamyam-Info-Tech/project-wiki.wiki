# Ownership Chain

Every stage in our SDLC has exactly ONE owner. No shared ownership, no ambiguity.

## The Chain

```
Product ──→ AI ──→ Tech ──→ AI ──→ Tech ──→ AI ──→ Product ──→ AI ──→ Tech ──→ Done
  FRD      Plan    Approve  Build   Review  Stage   Review    Rework  Deploy
```

## Who Does What

### Product Owns

| Stage | Action |
|-------|--------|
| PRD (Wiki) | Reviews and edits AI-generated PRD |
| FRD Draft | Writes feature scope, links to PRD |
| Staging Review | Tests feature on staging environment |
| Moves to Ready for Production | Approves for release |

### Tech Owns

| Stage | Action |
|-------|--------|
| Tech Plan Approved | Reviews execution plan, adds DOs/DON'Ts |
| Code Review | Reviews AI-generated PRs |
| Ready for Production | Deploys to production |
| Done | Confirms successful deployment |

### AI Owns

| Stage | Action |
|-------|--------|
| FRD Tech Plan Review | Generates execution plan from FRD |
| AI Development | Builds code (contract-first, BE+FE parallel) |
| Staging Ready | Deploys to staging, generates prod checklist |
| Rework | Applies changes from staging feedback |

## The Golden Rule

> **AI never gives itself permission to work.**
> Only humans move tickets into AI columns.
> AI moves tickets OUT when it's done — "your turn."
