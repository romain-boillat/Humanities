# Humanities Plan

## Product Direction

Humanities should teach social sciences through multiple complementary mental models, not through one linear course format.

The same underlying knowledge base should feed:

- a gamified skill tree
- a timeline view
- a knowledge graph
- guided quests
- reading and concept pages

## Phase 0 - Infrastructure

- Connect the local repository to GitHub.
- Create and link the Base44 project.
- Define the GitHub/local/Base44 workflow.
- Establish initial product and design documentation.

## Phase 1 - Knowledge Model

- Define the first Base44 entities for disciplines, concepts, authors, works, periods, relations, quests, and user progress.
- Decide RLS defaults for public learning content versus user-owned progress.
- Generate TypeScript types from Base44 schemas.

## Phase 2 - Frontend Foundation

- Scaffold a Vite React TypeScript SPA.
- Add Base44 SDK client setup.
- Configure `base44/config.jsonc` site settings for `pnpm build`, `pnpm dev`, and `./dist`.
- Build the main app shell and navigation between learning modes.

## Phase 3 - First Learning Loop

- Implement one discipline path end to end.
- Add progress tracking.
- Add one timeline slice.
- Add one concept graph cluster.
- Deploy to Base44 and test the full loop.

## Phase 4 - Expansion

- Add richer author/work/concept relations.
- Introduce guided quests.
- Add editorial tooling or import workflows if needed.
- Evaluate AI agents for tutor-like explanations and guided exploration.
