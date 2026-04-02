# Onboarding a New Project

Step-by-step guide to set up the AI SDLC Pipeline for any project.

## Prerequisites

- GitHub org: Gamyam-Info-Tech
- Claude Code installed
- Figma MCP connected at https://claude.ai/settings/connectors

## Steps

### 1. Create Repos

Create 2 repos for your project:
- `project-name-be` (API/backend)
- `project-name-fe` (Web/mobile frontend)

Both repos stay **private**.

### 2. Copy Templates

```bash
# In your BE repo
cp -r template-api/.claude .claude/

# In your FE repo
cp -r template-web/.claude .claude/
```

### 3. Configure stack.yml

Edit `.claude/stack.yml` in each repo with your actual tech choices.

### 4. Create Project Board

Use the template board:
1. Go to [AI SDLC Pipeline template](https://github.com/orgs/Gamyam-Info-Tech/projects/4)
2. Click "Use template" → name it for your project
3. Or via CLI:

```bash
gh api graphql -f query='mutation {
  copyProjectV2(input: {
    projectId: "PVT_kwDODAt_ac4BTgyC"
    ownerId: "ORG_NODE_ID"
    title: "Your Project Name"
  }) { projectV2 { url } }
}'
```

### 5. Create Labels

Run on each repo:

```bash
REPO="Gamyam-Info-Tech/your-repo"
gh label create "frd-review" --repo "$REPO" --color "1d76db" --description "FRD needs review"
gh label create "frd-approved" --repo "$REPO" --color "0e8a16" --description "FRD approved"
gh label create "ai-blocked" --repo "$REPO" --color "d93f0b" --description "AI needs clarification"
gh label create "needs-discussion" --repo "$REPO" --color "fbca04" --description "Needs sync"
gh label create "scope:be" --repo "$REPO" --color "5319e7" --description "Backend work"
gh label create "scope:fe-web" --repo "$REPO" --color "006b75" --description "Frontend web work"
gh label create "scope:fe-mobile" --repo "$REPO" --color "0052cc" --description "Frontend mobile work"
gh label create "scope:infra" --repo "$REPO" --color "c5def5" --description "Infrastructure work"
gh label create "hotfix" --repo "$REPO" --color "b60205" --description "Emergency hotfix"
gh label create "security-review" --repo "$REPO" --color "d93f0b" --description "Security review required"
gh label create "p0-critical" --repo "$REPO" --color "b60205" --description "Critical priority"
gh label create "p1-high" --repo "$REPO" --color "d93f0b" --description "High priority"
gh label create "p2-medium" --repo "$REPO" --color "fbca04" --description "Medium priority"
gh label create "p3-low" --repo "$REPO" --color "0e8a16" --description "Low priority"
```

### 6. Create PRD Wiki Page

Create a new page in the [project wiki](https://github.com/Gamyam-Info-Tech/project-wiki/wiki):
- Use the [PRD Template](PRD-Template) as your starting point
- Name: `YourProject-PRD`
- AI can generate the first draft: `@prd-writer "your product idea"`
- Product reviews and edits directly

### 7. Create First FRD

Create a GitHub Issue in the relevant repo:
- Title: Feature name
- Body: Feature scope, links to Wiki PRD
- Add to project board → lands in Backlog
- Product moves to FRD Draft when ready

### 8. Start the Pipeline

The ownership chain takes over from here.
See [AI SDLC Methodology](AI-SDLC-Methodology) for the full flow.
