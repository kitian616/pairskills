---
name: to-diagram
description: Create diagrams (architecture, deployment, sequence, activity, C4) from text or source code. Use when asked to create a diagram, generate mermaid, document architecture, or convert code to diagram.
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
| "class" · data model · entities & tables · schema | class |

| When you see | Category |
|---|---|
| anything marked new / existing / changed — any language, any notation | delta |
| otherwise | common |

## Elements

One vocabulary, two notations — mermaid is the primary output, PlantUML mirrors it. Element sets are closed per type: an element not in this API does not belong on the diagram.

`id` is the code identifier — the handle used on edges, in both notations. Optional slots are omitted; an omitted slot drops its `<br/>` line in mermaid (in PlantUML pass `""`).

### C4

| Element | Params | mermaid | PlantUML |
|---|---|---|---|
| Person | `id, name, description?` | `id([name<br/>description?])` — stadium | `Person(id, "name", "description?")` |
| System | `id, name, description?` | `id[name]` | `System(id, "name", "description?")` |
| System_Ext | `id, name, description?` | `id[name]` | `System_Ext(id, "name", "description?")` |
| Container | `id, name, technology, description?` | `id[name<br/>technology<br/>description?]` | `Container(id, "name", "technology", "description?")` |
| ContainerDb | `id, name, technology` | `id[(name<br/>technology)]` — cylinder | `ContainerDb(id, "name", "technology")` |
| Component | `id, name, technology?, description?` | `id[name<br/>technology?<br/>description?]` | `Component(id, "name", "technology?", "description?")` |
| Rel | `from, to, description, technology?` | `from -->\|description<br/>technology?\| to` | `Rel(from, to, "description", "technology?")` |
| System_Boundary / Container_Boundary / Boundary | `id, name` | `subgraph "name"` | `Macro(id, "name") { ... }` |

Levels: context — Person · System · System_Ext; container — Container, data stores as ContainerDb; component — Component, with the host container as context.

In mermaid, line 1 declares the level (`%% C4Container`) and each element sits under its `%%` type header (`%% Person`, `%% Rel`; ContainerDb nodes tag as `%% Container`); `%%` takes its own line — mermaid has no trailing comments.

### UML

| Diagram | Element | Params | mermaid | PlantUML |
|---|---|---|---|---|
| deployment | node | `id, name, technology?` | `id[name<br/>technology?]`; group: `subgraph "name"` | `node "name\ntechnology?" as id`; group: `node "name" { ... }` |
| deployment | database | `id, name, technology?` | `id[(name<br/>technology?)]` | `database "name\ntechnology?" as id` |
| deployment | communication path | `from, to, mechanism?` | `from --> to`; with mechanism: `from -.mechanism.-> to` | `from --> to` |
| sequence | participant | `id, display?, role?` | `participant id [as "display"]` | `[role ]participant id` — role ∈ `actor`, `database` |
| sequence | Message | `from, to, label, sort` | `from->>to: label` — sort: sync `->>` / reply `-->>` / async `-)`; activation `+` after arrowhead, `-` on return | `from -> to : label` / reply `-->` / async `->>`; `++` / `--` after participant |
| sequence | Combined Fragment | `kind, guard?` | `alt [guard] ... else ... end` — kind ∈ `alt`, `opt`, `loop` | identical |
| activity | Action | `id, name` | `id[name]` | `:name;` |
| activity | Decision | `id, question` | `id{question}` | `if (question) then (Yes) ... else ... endif` |
| activity | Initial / Final | `id, label` | `id([label])` — stadium | `start` / `stop` |
| activity | Control Flow | `from, to, guard?` | `from -->\|guard?\| to` | `then (guard)` / `else` |
| class | class | `id, stereotype?, attributes` | in `classDiagram`: `class id { «stereotype»? attributes }` | `class id <<stereotype>>? { attributes }` + `hide circle` |
| class | composition | `whole, part` | `Whole *-- Part` | `Whole *-- Part` |
| class | dependency | `from, to, stereotype?` | `from ..> to : «stereotype»` | `from ..> to : <<stereotype>>` |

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
- Node names are the code's own identifiers — English concept name, short gloss allowed (`SpecRunPage · run detail page`), never a file path.
- Nodes carry their specifics — stack, version, port, replicas — not a bare name?
- Architecture edges say what the source does with the target — a verb phrase reading "A <label> B" ("Reads from and writes to", "Validates credentials using"), technology in the second slot ([SQL], [HTTPS]); no bare edges, no filler ("calls", "uses")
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
| class | [common](./references/diagrams/class-common.mmd) · [delta](./references/diagrams/class-delta.mmd) | [common](./references/diagrams/class-common.puml) · [delta](./references/diagrams/class-delta.puml) |