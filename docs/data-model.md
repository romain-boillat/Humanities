# Humanities Data Model

## Current Builder State

The first Base44 knowledge model is now defined locally in `base44/entities/`.

It follows the graph-first MVP direction from `docs/product-architecture.md`: a small shared corpus model powers the skill tree, timeline, knowledge graph, quests, and reading pages.

## Entities

### KnowledgeNode

Reusable social-science object. It can represent a discipline, concept, author, work, event, period, school, method, or question.

Main uses:

- reading and concept pages
- graph nodes
- timeline markers and periods
- skill-tree nodes
- quest entry points

### KnowledgeRelation

Typed edge between two knowledge nodes.

Main uses:

- influence, critique, belonging, and opposition links
- prerequisite and unlock relations
- chronological relations
- graph edge rendering

### LearningUnit

Playable or teachable step that wraps one or more knowledge nodes for a learning mode.

Main uses:

- skill-tree steps
- quest steps
- timeline prompts
- reading challenges

### Quest

Curated route through learning units and knowledge nodes.

Main uses:

- guided paths
- first learning loop tests
- future onboarding routes

## Access Model

Public exploration is the default for the MVP.

The content entities use:

- public read access
- admin-only create, update, and delete access

`UserProgress` is intentionally not implemented yet. It remains a later entity because account-based progression should not block public exploration.

## Next Data Step

Define the first fake corpus after these schemas are deployed or when the frontend needs mock data. The first corpus should be small enough to validate every learning mode end to end.
