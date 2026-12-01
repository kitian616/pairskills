# Activity Diagrams Guide

Activity diagrams show workflows, business processes, and algorithmic flows.

## Basic Syntax

### Simple Linear Flow

```mermaid
flowchart TD
    Start([Start Process]) --> Step1[Validate Input]
    Step1 --> Step2[Process Data]
    Step2 --> Step3[Save Results]
    Step3 --> End([End Process])
```

### Decision Points

```mermaid
flowchart TD
    Start([Start]) --> Input[Get User Input]
    Input --> Valid{Input Valid?}
    Valid -->|Yes|Process[Process Request]
    Valid -->|No|Error[Show Error]
    Process --> Save{Save Success?}
    Save -->|Yes|Success[Show Success Message]
    Save -->|No|Retry{Retry?}
    Retry -->|Yes|Process
    Retry -->|No|Fail[Show Failure]
    Error --> End([End])
    Success --> End
    Fail --> End
```

## Delta

The decision-points flow above, evolved to v2 — fraud screening added, processing goes async, the retry loop moves downstream:

```mermaid
flowchart TD
    Start([Start]) --> Input[Get User Input]
    Input --> Valid{Input Valid?}
    Valid -->|Yes|Fraud{"+ Fraud OK?"}
    Valid -->|No|Error[Show Error]
    Fraud -->|Yes|Process["Δ Process Request<br/>now async"]
    Fraud -->|No|Error
    Process --> Save{Save Success?}
    Save -->|Yes|Success[Show Success Message]
    Save -->|No|Retry{"− Retry?"}
    Retry -->|Yes|Process
    Retry -->|No|Fail[Show Failure]
    Error --> End([End])
    Success --> End
    Fail --> End

    classDef added stroke:#57AB5A,stroke-width:2px
    classDef changed stroke:#DAAA3F,stroke-width:2px
    classDef removed stroke:#F47067,stroke-width:2px,stroke-dasharray:5 5

    class Fraud added
    class Process changed
    class Retry removed
```

Ledger:

- ADDED Fraud OK? — screen before processing
- CHANGED Process Request: sync → async
- REMOVED Retry? — retries now handled by the queue consumer

## Best Practices

### Consistent Decision Logic

```mermaid
flowchart TD
    Check{Is Valid?}
    Check -->|Yes|Success[Continue]
    Check -->|No|Error[Show Error]

    %% Always use Yes/No, True/False, or Success/Failure
    %% Be consistent throughout the diagram
```
