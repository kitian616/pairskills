---
name: explain-arch
description: Explain code structure — as-is or a planned change — as reviewable artifacts for engineer-AI collaboration. Use when asked to explain how code is structured, clarify a module's responsibilities, or present a change plan before implementation.
---

Architecture as the collaboration surface: explain a system — or a change to it — with reviewable artifacts. Review happens on these artifacts; everything below the interface is implementation freedom and stays out of review.

## Artifacts

| Artifact | Answers | When |
|---|---|---|
| Module Diagram | What the system is made of; where the change lands | always |
| Module Contract | What each module promises; which data it owns | always — one per module under discussion |
| Data Model Diagram | How the module contracts' data types relate | when data types span more than one module |
| Data Story | How module contract values change in one concrete execution | when runtime behavior or state transitions need review |

Order: Module Diagram → Module Contract → Data Model Diagram → Data Story.

## Module Diagram

Call the Skill tool with "to-diagram".

## Module Contract

One contract per module under discussion — in change mode, every added or changed module. Everything in the target language's own syntax, directly usable as code:

- Public method signatures (name, parameters, return type) — never method bodies, never private members.
- Boundary DTOs — request/response types (`interface CreateOrderRequest { customer_id, items }`).
- In-memory entities — domain classes (`class Order { order_id, status }`).
- Persisted tables — `CREATE TABLE` / migration / ORM model of the tables the module owns.
- Storage ownership: each data type appears in exactly one module's contract.
- No natural-language capability lists ("this module handles…") — the definition is the description.
- A changed definition on an existing type states old → new, mirroring the diagram's changed labels.
- Modules with no contract are still on the diagram; diagram-only means "exists, not part of this discussion".

## Data Model Diagram

Call the Skill tool with "to-diagram" and choose class.

- One node per contract data type — boundary DTOs stereotyped «dto», in-memory entities «entity», persisted tables «table» — the same identifier the contract defines.
- Composition / association within a form; across forms: «bind» (boundary DTO → in-memory entity), «persist» (in-memory entity → persisted table).
- The diagram names types and relations only — fields live in the contracts.

## Data Story

One concrete execution showing how contract **values** change, using one scenario from trigger to final state.

- Start with Scenario Constants and an Object/File Map; every object has name, type, scope, and persistence before use.
- Stage format: Trigger → Input → Transform → Output → Persist → Lineage → State — data enters and leaves as boundary DTOs, transforms through in-memory entities, and persists as persisted tables.
- First appearance of data in full; later stages show only the increment.
- Persisted-table records are complete, or explicit references to the full record; no placeholders.
- Runtime identifiers are literal or derived by a stated deterministic rule; hashes are full or reproducible from shown input.
- Variants are state deltas against the main story. Include failure/recovery when it changes identity, durability, effective state, or replay semantics.

## Keeping the Artifacts in Sync

- Module contract, diagram, and story names are the same identifiers — no paraphrase.
- Every Data Story stage maps to a module-contract operation.
- Every data-model node is a contract type; every «bind» / «persist» edge names a conversion the code must contain.
- If implementation later forces a contract change, update the artifacts first; they stay the source of truth.

## Before you finish

- Artifacts are in order: Module Diagram → Module Contract → Data Model Diagram → Data Story?
- Diagram follows to-diagram's audit (level, names, edge mechanisms, delta convention)?
- Every added / changed module has a contract, and every contract data type appears on the data model diagram with the same name?
- Story objects are typed and located before use; persisted examples are complete; stages map to contract operations?
- Could a reviewer approve or reject from these artifacts alone, without reading any implementation?