# Activity Diagrams Example

Activity diagrams show workflows, business processes, and algorithmic flows.

## Common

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

    %% Always use Yes/No, True/False, or Success/Failure
    %% Be consistent throughout the diagram
```

## Delta

The decision-points flow above, evolved to v2 — fraud screening added, processing goes async, the retry loop moves downstream:

```mermaid
flowchart TD
    Start([Start]) --> Input[Get User Input]
    Input --> Valid{Input Valid?}
    Valid -->|Yes|Fraud{"+ Fraud OK?"}
    Valid -->|No|Error[Show Error]
    Fraud -->|Yes|Process["Δ Process Request<br/>sync → async"]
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

