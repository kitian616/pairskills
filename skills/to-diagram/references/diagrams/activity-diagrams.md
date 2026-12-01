# Activity Diagram Guide

Activity diagrams show workflows, business processes, and algorithmic flows. They're perfect for documenting user actions, system processes, and decision trees.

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

### 1. Keep Flows Focused

- **Single purpose**: One activity diagram = one workflow
- **Limit complexity**: Max 15-20 nodes per diagram
- **Break down**: Split complex flows into multiple diagrams

### 2. Use Clear Naming

```mermaid
flowchart TD
    %% Good: Clear, action-oriented labels
    Start([Start Order Process])
    Validate[Validate Order Items]
    Calculate[Calculate Total Price]

    %% Avoid: Vague labels
    %% Process1[Process]
    %% DoStuff[Do Stuff]
```

### 3. Consistent Decision Logic

```mermaid
flowchart TD
    Check{Is Valid?}
    Check -->|Yes|Success[Continue]
    Check -->|No|Error[Show Error]

    %% Always use Yes/No, True/False, or Success/Failure
    %% Be consistent throughout the diagram
```

### 4. Handle Error Paths

Always show what happens when things go wrong:

```mermaid
flowchart TD
    Start([Start]) --> Process[Process Request]
    Process --> Result{Success?}
    Result -->|Yes|Happy[Complete]
    Result -->|No|Retry{Can Retry?}
    Retry -->|Yes|Process
    Retry -->|No|Fail[Mark Failed]
    Fail --> Alert[Alert Admin]
    Alert --> End([End])
    Happy --> End
```

### 5. Use Subgraphs for Organization

```mermaid
flowchart TD
    Start([Start])

    subgraph Validation
        V1[Check Input]
        V2[Validate Schema]
        V3[Check Permissions]
    end

    subgraph Processing
        P1[Transform Data]
        P2[Enrich Data]
        P3[Calculate Results]
    end

    subgraph Persistence
        S1[Save to DB]
        S2[Update Cache]
        S3[Index Search]
    end

    Start --> V1
    V1 --> V2
    V2 --> V3
    V3 --> P1
    P1 --> P2
    P2 --> P3
    P3 --> S1
    S1 --> S2
    S2 --> S3
    S3 --> End([End])
```
