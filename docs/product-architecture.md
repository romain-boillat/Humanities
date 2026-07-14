# Product Architecture

## Planning Boundary

This document belongs to the planner track. It captures product and architecture decisions before builder work begins.

The builder track should implement from this documentation rather than inventing the product model while coding.

## MVP Intent

The MVP is not a complete social-science encyclopedia. It is a test instrument for multiple learning experiences over one shared knowledge base.

The initial content can be fake or schematic. The goal is to validate:

- whether one model can support several reading modes
- whether the interface feels like an immersive learning experience
- whether the data model stays small enough to reason about
- whether public exploration works before account-based progression

The MVP should not attempt to enumerate all disciplines. Disciplines can exist as tags, filters, or nodes, but the first test corpus can be narrow and artificial.

## Content Tone

The tone should be official, narrative, and inviting. The interface may feel game-like, but the content quality should aspire to university-level clarity and rigor.

Fake content is acceptable for testing structure, but it should still imitate the density and seriousness of future real content.

## Core Product Hypothesis

Humanities should have one knowledge base and several lenses.

The same records should be readable as:

- a skill tree
- a timeline
- a knowledge graph
- a guided quest
- a future mini-game scenario

If a view needs its own isolated data model, that is a warning sign. View-specific metadata is allowed, but the core entities should remain shared.

## Recommended Data Model

For the MVP, prefer a graph-first model with generic nodes and typed relations.

### KnowledgeNode

Represents any meaningful social-science object.

Candidate `type` values:

- `discipline`
- `concept`
- `author`
- `work`
- `event`
- `period`
- `school`
- `method`
- `question`

Likely fields:

- `title`
- `type`
- `summary`
- `body`
- `start_date`
- `end_date`
- `discipline_tags`
- `difficulty`
- `status`
- `visual_glyph`

### KnowledgeRelation

Connects two nodes with a typed edge.

Candidate relation types:

- `influences`
- `critiques`
- `belongs_to`
- `precedes`
- `contemporary_with`
- `prerequisite_for`
- `illustrates`
- `opposes`
- `derived_from`

Likely fields:

- `source_node_id`
- `target_node_id`
- `type`
- `label`
- `description`
- `strength`
- `directional`

### LearningUnit

Turns knowledge into a playable or teachable step.

Likely fields:

- `title`
- `summary`
- `node_ids`
- `mode`
- `difficulty`
- `estimated_minutes`
- `prompt`
- `completion_rule`

### Quest

Curates a sequence or cluster of learning units.

Likely fields:

- `title`
- `summary`
- `unit_ids`
- `entry_node_id`
- `difficulty`
- `tone`

### UserProgress

Optional for the MVP. Useful once accounts exist.

Likely fields:

- `user_id`
- `entity_type`
- `entity_id`
- `state`
- `score`
- `last_seen_at`

## Public Access

For the MVP, the knowledge content should be publicly readable.

Account creation can exist, but should not block exploration. Saved progress can be introduced lightly or delayed until the first learning loop proves useful.

## View Strategy

### Skill Tree

Uses prerequisite and unlock relations. The layout should feel game-like: columns, tiers, locked/unlocked states, small badges, and compact node summaries.

### Timeline

Uses date fields and temporal relations. It should reveal authors, works, events, schools, and concepts as historically situated objects.

### Knowledge Graph

Uses the full relation set. It should support exploration, filtering, and focus states rather than trying to show everything at once.

### Quest Mode

Uses editorial sequencing. It should feel like a guided route through the same graph, not a separate course system.

### Mini-Games

Deferred. They should be small experiments over graph subsets, such as matching authors to concepts, ordering events, or repairing broken relations.

## Technical Direction

The preferred future frontend stack remains:

- Vite
- React
- TypeScript
- Base44 SDK
- React Flow for graph-like canvases
- D3 only where custom layout or visualization math is needed

The UI architecture should separate:

- data access
- graph transformation helpers
- shared UI primitives
- view-specific layout components
- game/progress state

## Open Product Questions

- What fake corpus should be used first?
- Should the first route open on a map of modes or directly on the skill tree?
- How much login UI is acceptable before it harms public exploration?
- What is the smallest learning unit that still feels meaningful?
- Which visual metaphor should dominate: atlas, arcade, constellation, or strategy map?
