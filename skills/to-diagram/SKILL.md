---
name: to-diagram
description: Create diagrams (architecture, deployment, sequence, activity, data-flow, C4) from text or source code. Use when asked to create a diagram, generate mermaid, document architecture, or convert code to diagram.
---

## Choose the Right Diagram

| When you see | Type |
|---|---|
| "architecture" · components · directory structure | architecture |
| "deployment" · infrastructure · k8s · config files | deployment |
| "API" · "Event" · interactions · method call chains | sequence |
| "workflow" · business logic · branches/loops | activity |
| "data flow" · data changes state/storage · lineage | data-flow |

| When you see | Category |
|---|---|
| anything marked new / existing / changed — any language, any notation | delta |
| otherwise | common — no markers |

## Map Code to Diagram Elements

**Architecture**
- Packages, modules, classes → Components
- Import/dependency statements → Relationships
- Annotations/decorators → Component roles

**Deployment**
- `application.yml`, `docker-compose.yml` → Services
- Port configurations → Network connections
- Environment variables → External dependencies

**Sequence**
- Method owners (classes, modules) → Participants
- Method calls → Messages
- Return statements → Responses

**Activity**
- Conditional statements (`if`, `switch`) → Decision nodes
- Loops (`for`, `while`) → Loop nodes
- Function calls → Activities

**Data-flow**
- Dataclasses, schemas, CSV/JSON records → Data entities
- Files, tables, object stores → Data stores
- Function parameters/returns → Transformations
- Cache or query results → Memory/derived views
- Persisted lineage/provenance → Data entities, not annotations

## Delta

| Status | Marker | Treatment | Theme class |
|---|---|---|---|
| Added | `+ ` label prefix | solid | `added` |
| Changed | `Δ ` label prefix | solid; ledger states old → new | `changed` |
| Removed | `− ` label prefix | dashed outline/edge | `removed` |
| Unchanged | no marker | default role | — |

- Marker is primary, color reinforces — the diagram must read in monochrome.
- Retained elements keep name and position; a replacement is one removal plus one addition, never a change.
- Follow with a ledger — one line per change (`CHANGED Orders API: direct dispatch → enqueue`); never narrate unchanged elements.
- Small changes: mark a single current-state diagram. Larger: Before/After panels, ~8 elements max per panel.

## Before you finish

- All nodes the same kind of thing? Whatever level the diagram picks, a method call, file path, or private member among them is a leak.
- One question answered?
- Node names are the code's own identifiers — English concept name, short gloss allowed (`SpecRunPage · 运行详情页`), never a file path.
- Nodes carry their specifics — stack, version, port, replicas — not a bare name?
- Every edge names its mechanism — "calls" / "uses" is not a mechanism; HTTP method, SQL, in-process call are.
- Data-flow: nodes are data entities/stores/views, edges are transformations with producer functions.
- Data-flow: every persistent node has an identity/key; memory, persistent, and derived views are distinct.
- Failure paths drawn?
- Anything marked new / existing / changed? → that's delta, use the convention above.

## Theme

Diagrams use mermaid defaults so they adapt to the viewer's theme. Only delta diagrams take custom accent colors — see [theme.md](./references/diagrams/theme.md).

## Examples

- [architecture(with delta)](./references/diagrams/architecture-diagrams.md)
- [deployment(with delta)](./references/diagrams/deployment-diagrams.md)
- [sequence(with delta)](./references/diagrams/sequence-diagrams.md)
- [activity(with delta)](./references/diagrams/activity-diagrams.md)