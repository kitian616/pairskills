# Concepts

One vocabulary, two notations. Every example ships as a pair: `*.mmd` (mermaid — the primary, publishable output) and `*.puml` (PlantUML — a supplementary UML view for local review). Both bind to the same concepts.

Element sets are **closed per diagram**: a node that matches no concept here does not belong on the diagram.

Arrows are not concepts. A sequence arrow is one element — a **Message** — whose sort (sync / reply / async) is encoded by line style, not a separate element per arrow shape.

## Shared Elements

Elements both families bind to.

| Concept | Standard basis | Meaning | Seen in |
|---|---|---|---|
| Person / Actor | C4 Person; UML Actor | external role (a human) | architecture-context, -container, sequence |
| database | «database» stereotype; C4 ContainerDb | data store — a shape / stereotype attribute, never a core element | architecture-container, deployment, sequence |

## Per-Diagram Elements

Required slots fill in order; in mermaid they become `<br/>`-separated label lines under the `%%` type tag.

### C4 — structural levels

Element slots — macros take `alias` first:

| Element | Slots |
|---|---|
| Person | name, description? |
| System / System_Ext | name, description? |
| Container | name, technology, description? |
| ContainerDb | name, technology |
| Component | name, technology?, description? |

Every edge is `Rel(source, target, description, technology?)` — description an intent phrase ("Browses products, places orders, tracks shipments"). Grouping constructs `System_Boundary` / `Container_Boundary` / `Boundary` are PlantUML C4 macros, not elements.

#### architecture-context — Level 1

Person · System · System_Ext. Grouping: —.

#### architecture-container — Level 2

Container; data stores as ContainerDb. Grouping: System_Boundary · Boundary.

#### architecture-component — Level 3

Component; the host container and external systems appear as context, not as Components. Grouping: Container_Boundary · Boundary.

### UML

#### deployment

- **Nodes**: `node(name, technology?)` — nestable; `database` for data stores
- **Edges**: communication path — connectivity only; name the mechanism only when it is the point (`replication`)
- **Grouping**: node nesting

#### sequence

- **Nodes**: Lifeline — `participant(name)`; role by head type (`actor` / `database`)
- **Edges**: Message — label = operation or endpoint + `{payload}`; sorts: sync / reply / async by line style; activation `+` / `-` rides on the call
- **Grouping**: Combined Fragment — `alt` / `opt` / `loop`

#### activity

- **Nodes**: Action — verb-phrase name; Decision — a question; initial / final nodes
- **Edges**: Control Flow — guard on branch exits, one consistent vocabulary (Yes / No)
- **Grouping**: —

#### class — data model

- **Nodes**: `class(name, stereotype?, attributes)` — one per data type; the stereotype names the data kind and is assigned by the calling skill.
- **Edges**: composition / association; conversions between classes are stereotyped dependencies — stereotype and direction named by the calling skill.
- **Grouping**: —

## Notation Bindings

| Concept | mermaid (primary) | PlantUML (supplementary) |
|---|---|---|
| Person | `([label])` stadium | `Person(...)` |
| System / System_Ext | `[label]` box | `System(...)` / `System_Ext(...)` |
| Container / Component | `[label]` box | `Container(...)` / `Component(...)` |
| database | `[(label)]` cylinder | `ContainerDb` / `database` |
| Rel | `-->\|label\|` | `Rel(...)` |
| Deployment node | `subgraph` / `[label]` | `node` |
| Action / Decision | `[label]` / `{question}` | `:label;` / `if` |
| Lifeline | `participant` | `participant` + head keyword |
| Message sort | `->>` / `-->>` / `-)` | `->` / `-->` / `->>` |
| Activation | `+` / `-` | `++` / `--` / `deactivate` |
| Combined fragment | `alt/else/end` `opt` `loop` | identical |
| Class | `classDiagram`, stereotype as first body line | `class <<stereotype>>` + `hide circle` |

Flowchart-based diagrams (architecture, deployment, activity) carry no element types in syntax, so types are declared as `%%` comments: line 1 states the level (`%% C4Container`), each node/edge group sits under its type header (`%% Person`, `%% Rel`). Sequence and class syntax already carry their types — no tags needed.
