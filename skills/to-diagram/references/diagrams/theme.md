# Theme

Diagrams use mermaid's default theme — no custom background, line, or node
styles — so they adapt to the viewer's light or dark theme. The only custom
colors are the delta accents below.

## Delta accents

| Class | Status | Stroke |
|---|---|---|
| `added` | new element | `#57AB5A` |
| `changed` | modified element | `#DAAA3F` |
| `removed` | deleted element | `#F47067`, dashed |

## Canonical block

Paste into delta diagrams; include only the classes used:

```
classDef added stroke:#57AB5A,stroke-width:2px
classDef changed stroke:#DAAA3F,stroke-width:2px
classDef removed stroke:#F47067,stroke-width:2px,stroke-dasharray:5 5
```

## PlantUML delta

Same palette, applied with the diagram type's tag mechanism — define only the statuses used:

| Diagram | Mechanism |
|---|---|
| C4 (architecture-*) | `AddElementTag("added", $bgColor="#57AB5A", $fontColor="#FFFFFF")` + `$tags="added"` on the element |
| deployment | `skinparam node`/`database { BackgroundColor<<added>> #57AB5A }` + `<<added>>` on the element |
| activity | `skinparam activity { BackgroundColor<<added>> #57AB5A }` + `:action; <<added>>` or `if (cond?) then (Yes) <<added>>` |
| sequence | `skinparam participant { BackgroundColor<<added>> #57AB5A }` + `<<added>>` on the participant |
| activity | `skinparam activity { BackgroundColor<<added>> #57AB5A }` + `:action; <<added>>` or `if (cond?) then (Yes) <<added>>` (needs PlantUML ≥ 1.2025-ish; older renderers error on the syntax) |

- C4 `AddElementTag` accepts `$borderStyle="dashed"` on the `removed` tag, mirroring the mermaid dashed stroke.
- Sequence messages have no tag mechanism — markers only, same as mermaid sequence.

## Principles

- Only delta diagrams carry custom styles; everything else renders with mermaid defaults.
- Sequence diagrams have no classDef support — there the `+` `Δ` `−` markers carry the delta alone.
- Accents touch the stroke only — fill and text stay theme-default, so the diagram reads on light and dark backgrounds.
- `removed` is always dashed in addition to red: status must survive monochrome.
- The `+` `Δ` `−` markers are primary; color only reinforces them.
