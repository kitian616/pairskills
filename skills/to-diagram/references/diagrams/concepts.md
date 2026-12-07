# Concepts

One vocabulary, two notations. Every example ships as a pair: `*.mmd` (mermaid — the primary, publishable output) and `*.puml` (PlantUML — a supplementary UML view for local review). Both bind to the same concepts. A node that matches no concept here does not belong on the diagram.

Arrows are not concepts. A sequence arrow is one element — a **Message** — whose sort (sync / reply / async) is encoded by line style, not a separate element per arrow shape.

## Shared Concepts

Semantic roles usable on any diagram.

| Concept | Standard basis | Meaning | Attaches to |
|---|---|---|---|
| Actor / Person | UML Actor; C4 Person | external role (a human) | any diagram |
| System / System_Ext | C4 Software System | black-box software system; `Ext` marks an ownership boundary | architecture diagrams, lifelines |
| database | «database» stereotype; C4 Container + technology; PlantUML preset shape | data store — a stereotype / technology attribute, never a core element | any diagram |
| «boundary» | UML stereotype (ECB) | interface layer, gateway | components, lifelines |
| «control» | UML stereotype (ECB) | business logic, coordinator | components, lifelines |
| «entity» | UML stereotype (ECB) | business entity, data object | components, lifelines |

C4 supplies the structural levels (Person → System → Container → Component); the ECB stereotypes supply semantic roles. The two axes are orthogonal and compose: a Container can be a «control».

The three ECB stereotypes are available vocabulary — no example uses them yet.

## Per-Diagram Vocabulary

Each diagram type is a subset of the shared concepts plus its own structural elements.

| Diagram | UML family | Nodes | Edges | Grouping |
|---|---|---|---|---|
| architecture-context | structure (C4 L1) | Person, System, System_Ext | Rel | — |
| architecture-container | structure (C4 L2) | + Container (databases, queues live here) | Rel | System boundary |
| architecture-component | structure (C4 L3) | + Component | Rel | Container boundary |
| deployment | deployment | Deployment Node (nestable) | Communication Path | environment / AZ |
| sequence | interaction | Lifeline (head = a shared concept) | Message (sync / reply / async), Activation | Combined Fragment (alt / opt / loop) |
| activity | behavior | Action, Decision / Merge, Initial / Final | Control Flow (guard: Yes / No) | — |

## Notation Bindings

| Concept | mermaid (primary) | PlantUML (supplementary) |
|---|---|---|
| Actor | `actor` (sequence) · `([name])` (flowchart) | `actor` |
| Lifeline role | `participant` only — role goes in the name | `participant` `boundary` `control` `entity` `database` |
| Message: sync / reply / async | `->>` / `-->>` / `-)` | `->` / `-->` / `->>` |
| Activation | `+` / `-` | `++` `--` `deactivate` |
| Combined fragment | `alt/else/end` `loop` `opt` | identical |
| System / Container / Component | flowchart box + `%%` type tag | `rectangle` `component` `database` `queue` |
| Deployment node | `subgraph` | `node` |
| Action / Decision | `[box]` / `{diamond}` / `([stadium])` | `start` `stop` `if/then/else` |

Flowchart-based diagrams (architecture, deployment, activity) have no element types in syntax, so types are declared as `%%` comments: the first line states the level (`%% C4Container`) and nodes group under type headers (`%% Person`, `%% Container`, `%% System_Ext`). Sequence syntax already carries its types — no tags needed.
