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

    classDef startEnd fill:#E6E6FA,stroke:#333,stroke-width:2px,color:darkblue
    classDef process fill:#90EE90,stroke:#333,stroke-width:2px,color:darkgreen

    class Start,End startEnd
    class Step1,Step2,Step3 process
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

    classDef startEnd fill:#E6E6FA,stroke:#333,stroke-width:2px,color:darkblue
    classDef process fill:#90EE90,stroke:#333,stroke-width:2px,color:darkgreen
    classDef decision fill:#FFD700,stroke:#333,stroke-width:2px,color:black
    classDef error fill:#FFB6C1,stroke:#DC143C,stroke-width:2px,color:black
    classDef success fill:#90EE90,stroke:#2E7D2E,stroke-width:2px,color:darkgreen

    class Start,End startEnd
    class Input,Process process
    class Valid,Save,Retry decision
    class Error,Fail error
    class Success success
```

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
