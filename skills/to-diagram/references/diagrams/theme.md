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

## Principles

- Only delta diagrams carry custom styles; everything else renders with mermaid defaults.
- Accents touch the stroke only — fill and text stay theme-default, so the diagram reads on light and dark backgrounds.
- `removed` is always dashed in addition to red: status must survive monochrome.
- The `+` `Δ` `−` markers are primary; color only reinforces them.
