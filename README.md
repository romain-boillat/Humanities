# Humanities

Humanities is a Base44-compatible learning app for the social sciences.

The project is an open learning playground: one shared social-science knowledge base, several ways to read it, and a game-like interface that stays minimal rather than dashboard-like.

The MVP uses fictional or placeholder content. Its purpose is to test the experience, data model, and reading modes before investing in a real corpus.

## Experience Modes

- skill-tree progression
- historical timeline exploration
- knowledge graph navigation
- guided quests and reading paths
- future experimental mini-games

## Current State

- GitHub repository: `romain-boillat/Humanities`
- Base44 project: created and linked locally
- Local Base44 CLI: installed as a dev dependency
- Knowledge model: first local Base44 entity schemas defined
- Frontend implementation: not scaffolded yet
- Planning conversation: product and architecture documentation
- Builder conversation: implementation from agreed documentation

## Main Commands

```bash
pnpm base44:whoami
pnpm base44:types
pnpm base44:deploy
```

The local Base44 app link is stored in `base44/.app.jsonc` and intentionally ignored by Git.

## Product Principles

- Public exploration first; authentication can exist but should not block browsing in the MVP.
- The same knowledge base should power every view.
- The content tone should be narrative and engaging, but academically credible.
- The interface should feel more like a small learning game or interactive atlas than a conventional app.

## Planning Docs

- [Product architecture](docs/product-architecture.md)
- [Data model](docs/data-model.md)
- [Base44/Git workflow](docs/base44-git-workflow.md)
- [Plan](PLAN.md)
- [Features](FEATURES.md)
- [Design system](DESIGN_SYSTEM.md)
