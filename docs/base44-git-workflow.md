# Base44, GitHub, And Local Workflow

## Current Setup

- Local repo: `/Users/romainboillat/Documents/Humanities`
- GitHub remote: `https://github.com/romain-boillat/Humanities.git`
- Branch: `main`
- Base44 project: created from this local repo
- Base44 CLI: installed locally as `base44` through `pnpm`
- Base44 auth: authenticated as `romain@numera.swiss`

`base44/.app.jsonc` links this checkout to the Base44 cloud app. It is intentionally ignored because Base44 documents it as local link metadata.

In Codex, commands currently use the bundled Node/pnpm runtime. A normal terminal outside Codex may need Node.js and pnpm installed before the same scripts work directly.

## Source Of Truth

GitHub should be the source of truth for code and versioned configuration.

Versioned:

- `package.json`
- `pnpm-lock.yaml`
- `base44/config.jsonc`
- `base44/entities/*.jsonc`
- `base44/functions/**`
- `base44/agents/*.jsonc`
- `base44/connectors/*.jsonc`
- app source files, once scaffolded
- product docs such as `PLAN.md`, `FEATURES.md`, and `DESIGN_SYSTEM.md`

Not versioned:

- `node_modules/`
- build output such as `dist/`
- `.env*`
- `base44/.app.jsonc`
- generated `base44/.types/`

## Recommended Triangulation

1. Work locally in Codex.
2. Keep Base44 resource definitions in files.
3. Generate Base44 types after changing resources.
4. Build locally.
5. Commit and push to GitHub.
6. Deploy to Base44 from the same local state.

This keeps the chain legible:

```text
local Codex workspace -> Git commit -> GitHub main -> Base44 deploy
```

## Base44 Creation Choice

For this repo, the first Base44 setup used the `backend-only` template.

Reason:

- the GitHub repo already existed
- we wanted to establish the Base44 app link without generating the Humanities UI yet
- the frontend framework decision can still be made cleanly

When the frontend starts, the likely direction is:

- Vite
- React
- TypeScript
- Base44 SDK
- `dist/` as the Base44 site output

At that point, uncomment and finalize the `site` block in `base44/config.jsonc`.

## Base44 Commands

Use local scripts:

```bash
pnpm base44:whoami
pnpm base44:types
pnpm base44:deploy
pnpm base44:site:deploy
```

Typical future deploy:

```bash
pnpm build
pnpm base44:types
pnpm base44:deploy
```

## Data Model Implications

Base44 entities are JSONC schema files in `base44/entities/`.

For Humanities, the first likely entities are:

- `Discipline`
- `Concept`
- `Author`
- `Work`
- `School`
- `Period`
- `Relation`
- `LearningNode`
- `Quest`
- `UserProgress`

Public learning content can probably be readable by all users, while progress should be owner-scoped. RLS needs to be decided before real data is imported.

## Deployment Implications

Base44 hosting serves SPAs through one `index.html`. Client-side routing is appropriate.

`base44 deploy -y` can deploy:

- entity schemas
- functions
- agents
- connectors
- auth config
- built site files, once `site.outputDirectory` is configured

Until the frontend exists, deployment is useful mainly for backend resources and project configuration.

Current deploy check: `base44 deploy -y` succeeds and reports that there are no resources yet to deploy.
