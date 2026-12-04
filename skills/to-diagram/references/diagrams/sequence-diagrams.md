# Sequence Diagrams Example

This guide shows how to create effective UML sequence diagrams using Mermaid syntax with clear message flows.

## Common

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant DB

    Client->>+API: POST /users {email}

    alt Email format valid
        API->>+DB: INSERT user
        DB-->>-API: Success
        API-->>-Client: 201 Created
    else Email format invalid
        API-->>Client: 400 Bad Request
    end

    %% Use Alt/Opt/Loop Fragments Sparingly
```

## Delta

The user-creation flow above, with an email-uniqueness cache added — sequence diagrams carry no colors, so markers do all the work:

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Cache as "+ Cache"
    participant DB

    Client->>+API: POST /users {email}

    alt Email format valid
        API->>Cache: "+ GET email:{email}"
        Cache-->>API: "+ miss"
        API->>+DB: INSERT user
        DB-->>-API: Success
        API->>Cache: "+ SET email:{email}"
        API-->>-Client: 201 Created
    else Email format invalid
        API-->>Client: 400 Bad Request
    end
```
