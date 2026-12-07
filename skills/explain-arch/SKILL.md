---
name: explain-arch
description: Explain code structure as reviewable artifacts — module diagram, interface contracts, data flow, and a concrete data story. Use when asked to explain how code is structured, clarify a module's responsibilities, or present a change plan before implementation.
---

Architecture as the collaboration surface: explain a system — or a change to it — with reviewable artifacts. Review happens on these artifacts; everything below the interface is implementation freedom and stays out of review.

## Artifacts

| Artifact | Answers | When |
|---|---|---|
| Module Diagram | What the system is made of; where the change lands | always |
| Interface Contract | What each module promises to others | always — one per module under discussion |
| Data Flow Diagram | What data exists; how it is transformed, identified, stored | when data crosses modules/stages or persists |
| Data Story | One concrete execution of the data flow | when runtime behavior or state transitions need review |

Order: Module Diagram → Interface Contract → Data Flow Diagram → Data Story.

## Module Diagram

Call the Skill tool with "to-diagram".

## Interface Contract

One contract per module under discussion — in change mode, every added or changed module. Write it in the target language's own syntax (interface / trait / protocol / class public signatures):

- Public types, attributes, method signatures (name, parameters, return type) — never method bodies, never private members.
- Public data schemas belong here: fields, keys, serialization, storage ownership.
- No natural-language capability lists ("this module handles…") — the signature is the description.
- A changed signature on an existing module states old → new, mirroring the diagram's changed labels.
- Modules with no contract are still on the diagram; diagram-only means "exists, not part of this discussion".

## Data Flow Diagram

Call the Skill tool with "to-diagram" and choose data-flow.

- Nodes are data entities, stores, or views — never modules. Label each with type, storage, and identity/key.
- Edges are transformations, reads, or writes; label each with `module.function` and mechanism.
- Separate stored facts from derived views; derived views are query results, never storage.
- Separate definition-time dependencies (types, class attributes, DI declarations) from runtime instances (values, run ids, timestamps).
- If lineage/provenance is persisted, model it as data (run record, value ref, lineage edge), not prose.

## Data Story

One concrete execution of the Data Flow Diagram, using one scenario from trigger to final state.

- Start with Scenario Constants and an Object/File Map; every object has name, type, scope, and persistence before use.
- Stage format: Trigger → Input → Transform → Output → Persist → Lineage → State.
- First appearance of data in full; later stages show only the increment.
- Persisted examples are complete records, or explicit references to the full record; no placeholders.
- Runtime identifiers are literal or derived by a stated deterministic rule; hashes are full or reproducible from shown input.
- Variants are state deltas against the main story. Include failure/recovery when it changes identity, durability, effective state, or replay semantics.

## Keeping the Artifacts in Sync

- Contract, diagram, and story names are the same identifiers — no paraphrase.
- Every Data Story stage maps to a Data Flow Diagram edge.
- If implementation later forces a contract change, update the artifacts first; they stay the source of truth.

## Before you finish

- Artifacts are in order: Module Diagram → Interface Contract → Data Flow Diagram → Data Story?
- Diagram follows to-diagram's audit (level, names, edge mechanisms, delta convention)?
- Every added / changed node has a contract, and every contract maps to a diagram node with the same name?
- Data Flow nodes are data, edges are transformations, and every persistent node has an identity/key?
- Story objects are typed and located before use; persisted examples are complete; stages map to data-flow edges?
- Could a reviewer approve or reject from these artifacts alone, without reading any implementation?