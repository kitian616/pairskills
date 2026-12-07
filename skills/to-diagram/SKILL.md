---
name: to-diagram
description: Create diagrams (architecture, deployment, sequence, activity, data-flow, C4) from text or source code. Use when asked to create a diagram, generate mermaid, document architecture, or convert code to diagram.
---

## Choose the Right Diagram

| When you see | Type |
|---|---|
| system in its environment · users · external integrations | architecture-context |
| "architecture" · services · runtime units · tech stack | architecture-container |
| inside one service · its modules & layers · directory structure | architecture-component |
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
- Users & external systems → context nodes
- Services, apps, databases, queues → container nodes
- Modules/classes inside one service → component nodes
- Import/dependency statements → edges
- C4 macro names as `%%` comments above each node/edge run: `%% Person` / `%% Container` / `%% System_Ext` / `%% Component` / `%% Rel`; line 1 is `%% C4Context` / `%% C4Container` / `%% C4Component`; subgraphs get `%% System_Boundary` / `%% Container_Boundary` / `%% Boundary` above them (mermaid has no trailing comments — `%%` must be on its own line)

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
| Changed | `Δ ` label prefix | solid; label states old → new | `changed` |
| Removed | `− ` label prefix | dashed outline/edge | `removed` |
| Unchanged | no marker | default role | — |

- Marker is primary, color reinforces — the diagram must read in monochrome.
- Retained elements keep name and position; a replacement is one removal plus one addition, never a change.
- Small changes: mark a single current-state diagram. Larger: Before/After panels, ~8 elements max per panel.

## Before you finish

- All nodes the same kind of thing? Whatever level the diagram picks, a method call, file path, or private member among them is a leak.
- One question answered?
- Node names are the code's own identifiers — English concept name, short gloss allowed (`SpecRunPage · 运行详情页`), never a file path.
- Nodes carry their specifics — stack, version, port, replicas — not a bare name?
- Architecture edges say what the source does with the target — a verb phrase reading "A <label> B" ("Reads from and writes to", "Validates credentials using"), technology in the second slot ([SQL], [HTTPS]); no bare edges, no filler ("calls", "uses")
- Data-flow: nodes are data entities/stores/views, edges are transformations with producer functions.
- Data-flow: every persistent node has an identity/key; memory, persistent, and derived views are distinct.
- Failure paths drawn?
- Anything marked new / existing / changed? → that's delta, use the convention above.

## Theme

Diagrams use mermaid defaults so they adapt to the viewer's theme. Only delta diagrams take custom accent colors — see [theme.md](./references/diagrams/theme.md).

## Examples

Each type: a common base plus a delta evolved from it. Mermaid is primary; PlantUML mirrors it (C4 macros for the architecture types).

| Type | Mermaid | PlantUML |
|---|---|---|
| architecture-context | [common](./references/diagrams/architecture-context-common.mmd) · [delta](./references/diagrams/architecture-context-delta.mmd) | [common](./references/diagrams/architecture-context-common.puml) · [delta](./references/diagrams/architecture-context-delta.puml) |
| architecture-container | [common](./references/diagrams/architecture-container-common.mmd) · [delta](./references/diagrams/architecture-container-delta.mmd) | [common](./references/diagrams/architecture-container-common.puml) · [delta](./references/diagrams/architecture-container-delta.puml) |
| architecture-component | [common](./references/diagrams/architecture-component-common.mmd) · [delta](./references/diagrams/architecture-component-delta.mmd) | [common](./references/diagrams/architecture-component-common.puml) · [delta](./references/diagrams/architecture-component-delta.puml) |
| deployment | [common](./references/diagrams/deployment-common.mmd) · [delta](./references/diagrams/deployment-delta.mmd) | [common](./references/diagrams/deployment-common.puml) · [delta](./references/diagrams/deployment-delta.puml) |
| sequence | [common](./references/diagrams/sequence-common.mmd) · [delta](./references/diagrams/sequence-delta.mmd) | [common](./references/diagrams/sequence-common.puml) · [delta](./references/diagrams/sequence-delta.puml) |
| activity | [common](./references/diagrams/activity-common.mmd) · [delta](./references/diagrams/activity-delta.mmd) | [common](./references/diagrams/activity-common.puml) · [delta](./references/diagrams/activity-delta.puml) |