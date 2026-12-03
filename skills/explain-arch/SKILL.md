---
name: explain-arch
description: Explain code structure as reviewable artifacts — a module diagram (as-is, or with delta), code-level interface contracts, and a staged user story when data evolves across stages. Use when asked to explain how code is structured, clarify a module's responsibilities, or present a change plan before implementation.
---

Architecture as the collaboration surface: explain a system — or a change to it — with reviewable artifacts. Review happens on these artifacts; everything below the interface is implementation freedom and stays out of review.

## Artifacts

| Artifact | Answers | When |
|---|---|---|
| Module Diagram | What the system is made of; where the change lands | always |
| Interface Contract | What each module promises to others | always — one per module under discussion |
| User Story | How the same data changes from stage to stage | when the same data passes through stages and changes per stage |

## Module Diagram

Call the Skill tool with "to-diagram".

## Interface Contract

One contract per module under discussion — in change mode, every added or changed module. Write it in the target language's own syntax (interface / trait / protocol / class public signatures):

- Public types, attributes, method signatures (name, parameters, return type) — never method bodies, never private members.
- No natural-language capability lists ("this module handles…") — the signature is the description.
- A changed signature on an existing module states old → new, mirroring the diagram's changed labels.
- Modules with no contract are still on the diagram; diagram-only means "exists, not part of this discussion".

## User Story

One concrete task enacted end-to-end through the stages, showing the data at each stage.

- Same scenario throughout — and when comparing systems, the same scenario in each, so stages and systems align side by side.
- First appearance of a piece of data in full; later stages show only the increment — unchanged content is never repeated.
- Entities (prompts, tools, configs) appear by name only; full definitions live in a single reference section, at API-doc completeness.
- Main flow only — boundaries and error handling belong to the implementation plan, not the story.
- Variant scenarios (recovery, alternate actors) are told as deltas against the main story, never retold.

## Keeping the Artifacts in Sync

- Contract module names and diagram node names are the same identifiers — no paraphrase.
- If implementation later forces a contract change, update the artifacts first; they stay the source of truth.

## Before you finish

- Diagram and contracts present — plus a story if data changes across stages?
- Diagram follows to-diagram's audit (level, names, edge mechanisms, delta convention)?
- Every added / changed node has a contract, and every contract maps to a diagram node with the same name?
- Signatures only — no bodies, no prose descriptions of behavior?
- Story: one scenario throughout, increments only after first appearance, definitions referenced not inlined?
- Could a reviewer approve or reject from these artifacts alone, without reading any implementation?
