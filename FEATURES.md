# Humanities Features

## Foundation

| Feature | Status | Notes |
| --- | --- | --- |
| GitHub repository connected | Done | `main` tracks `origin/main`. |
| Base44 project linked | Done | Local app link is ignored from Git. |
| Base44 CLI installed locally | Done | Managed through `pnpm`. |
| Deployment workflow documented | Done | See `docs/base44-git-workflow.md`. |
| Planner documentation loop | Active | Product decisions are captured before builder work. |

## Learning Views

| Feature | Status | Notes |
| --- | --- | --- |
| Skill tree | Planned | Gamified progression using prerequisites and unlocks. |
| Timeline view | Planned | Historical and intellectual chronology over the same dataset. |
| Knowledge graph | Planned | Nodes and typed relations across authors, works, concepts, events, periods, and schools. |
| Guided quests | Planned | Curated learning paths through the graph. |
| Reading/concept pages | Planned | Calm, reference-style learning pages. |
| Mini-game experiments | Later | Small game-like interactions using subsets of the knowledge graph. |

## MVP Product Choices

| Feature | Status | Notes |
| --- | --- | --- |
| Fake test corpus | Planned | Use placeholder content to validate structure and experience. |
| Public exploration | Planned | Most content should be accessible without login. |
| Optional account creation | Planned | Useful for future progress, but not a gate for MVP browsing. |
| Academic narrative tone | Planned | Engaging and official, with university-level quality expectations. |

## Data And Platform

| Feature | Status | Notes |
| --- | --- | --- |
| Generic knowledge node entity | Done | `KnowledgeNode` schema defined in `base44/entities/knowledge-node.jsonc`. |
| Typed relation entity | Done | `KnowledgeRelation` schema defined in `base44/entities/knowledge-relation.jsonc`. |
| Learning unit entity | Done | `LearningUnit` schema defined in `base44/entities/learning-unit.jsonc`. |
| Quest/path entity | Done | `Quest` schema defined in `base44/entities/quest.jsonc`. |
| User progress entity | Later | Only needed once account-based progress matters. |
| Type generation | Done | `base44:types` generated local SDK declarations. |
| Auth and progress | Optional MVP | Do not block public access. |
| Base44 deployment | Planned | Starts once the frontend exists and builds. |
