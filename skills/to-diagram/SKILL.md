---
name: to-diagram
description: Create diagrams (flowchart, sequence, class, ER, state, C4, architecture) from text or source code. Use when asked to create a diagram, generate mermaid, document architecture, or convert code to diagram.
---

Analyze source code and configuration files to generate accurate Mermaid diagrams across different languages, frameworks, and architectural patterns.

## Choose the Right Diagram

| When you see | Diagram |
|---|---|
| "architecture" · components · directory structure | [Architecture](./references/diagrams/architecture-diagrams.md) |
| "deployment" · infrastructure · k8s · config files | [Deployment](./references/diagrams/deployment-diagrams.md) |
| "API" · "Event" · interactions · method call chains | [Sequence](./references/diagrams/sequence-diagrams.md) |
| "workflow" · business logic · branches/loops | [Activity](./references/diagrams/activity-diagrams.md) |

## Map Code to Diagram Elements

**Architecture Diagrams:**
- Directory/package names/file names → Components
- Import/dependency statements → Relationships
- Annotations/decorators → Component roles

**Deployment Diagrams:**
- `application.yml`, `docker-compose.yml` → Services
- Port configurations → Network connections
- Environment variables → External dependencies

**Sequence Diagrams:**
- Method signatures → Participants
- Method calls → Messages
- Return statements → Responses

**Activity Diagrams:**
- Conditional statements (`if`, `switch`) → Decision nodes
- Loops (`for`, `while`) → Loop nodes
- Function calls → Activities

## Principles

- **One level per diagram** — all nodes are the same kind of thing; a method call (`UserRepository.findById`) or file path on a component diagram is a leak.
- **One question per diagram** — split overview and per-flow detail instead of stuffing.
- **Every edge names its mechanism** — REST, gRPC, SQL, in-process call.
- **Every node carries its specifics** — stack, version, port, size, replicas: whatever defines it in code or config, not a bare name.
- **Failure paths are part of the design** — draw them, in a separate diagram when needed.