# pairskills

Skills that make agents produce **reviewable, standardized architecture descriptions** — so engineers and AI can collaborate on architecture design, and software stays maintainable as agents write more of it.

## Why

Agents write code fast, but the design conversation around that code is still prose: long paragraphs nobody reviews, or diagrams that mix abstraction levels and name things that don't exist in the code. The engineer can't review what the agent is about to build, and the codebase drifts.

The fix is to make the architecture itself the collaboration surface:

- **Structure is reviewable** — a module diagram says what the system is made of, and where a change lands.
- **Contracts are reviewable** — code-level interface definitions say what each module promises, without constraining how it delivers.
- **Implementation below the interface is free** — not reviewed, not constrained.

When the artifacts are standard and checkable, reviewing a plan takes minutes. The human owns the design decisions; the agent owns the implementation.

## Skills

- **[explain-arch](./skills/explain-arch/SKILL.md)** — the entry point. Explains code structure (as-is, or a planned change) as reviewable artifacts: a module diagram, interface contracts, and a staged user story when data evolves across stages.
- **[to-diagram](./skills/to-diagram/SKILL.md)** — the diagram layer. Chooses the right diagram type, maps code to diagram elements, marks change with a delta convention, and audits the result before finishing. explain-arch delegates all drawing rules to it.

## How these skills are written

Written for agents, not humans — every line must change what the agent does:

- **Constraints land on judgment, not procedure** — tables and trigger tests ("anything marked new / existing / changed → delta"), not step-by-step scripts.
- **Single source of truth** — a rule lives in exactly one place: explain-arch owns contracts, to-diagram owns drawing.
- **Audit over prose** — each skill ends with post-work questions the agent must answer, not principles it read earlier and forgot.
- **Nothing the model already knows** — if a sentence wouldn't change the default behavior, it is deleted.
