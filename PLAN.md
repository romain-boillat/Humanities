# Humanities Plan

## Product Direction

Humanities should teach social sciences through multiple complementary mental models, not through one linear course format.

The MVP should not try to cover every discipline with real content. It should use fictional or placeholder material to test whether the model and interface can support several learning experiences.

The same underlying knowledge base should feed:

- a gamified skill tree
- a timeline view
- a knowledge graph
- guided quests
- reading and concept pages
- future mini-game experiments

## Phase 0 - Infrastructure

- Connect the local repository to GitHub.
- Create and link the Base44 project.
- Define the GitHub/local/Base44 workflow.
- Establish initial product and design documentation.

## Phase 1 - Knowledge Model

- Define a minimal graph-first Base44 model.
- Prefer generic nodes and typed relations for the MVP, then specialize later only when the content proves it needs it.
- Keep learning content publicly readable.
- Allow optional accounts for future progress, but do not require login to explore.
- Define the first fake corpus for testing several reading modes.
- Generate TypeScript types from Base44 schemas.

## Phase 2 - Frontend Foundation

- Scaffold a Vite React TypeScript SPA.
- Add Base44 SDK client setup.
- Configure `base44/config.jsonc` site settings for `pnpm build`, `pnpm dev`, and `./dist`.
- Build a game-like app shell and navigation between learning modes.
- Establish reusable UI primitives for nodes, edges, cards, badges, panels, and mode controls.

## Phase 3 - First Learning Loop

- Implement one fake knowledge cluster end to end.
- Make the same cluster readable as a skill tree, timeline, and knowledge graph.
- Add optional account creation and lightweight progress if it does not slow down public exploration.
- Deploy to Base44 and test the full loop.

## Phase 4 - Expansion

- Replace fake content with a first real academic-quality content slice.
- Add richer author/work/concept/event relations.
- Introduce guided quests.
- Add editorial tooling or import workflows if needed.
- Evaluate AI agents for tutor-like explanations and guided exploration.

## Planning Mode

This conversation is the planner track. It should refine documentation and product decisions, not implement the app.

The builder track should use these files as its source of truth when coding.
