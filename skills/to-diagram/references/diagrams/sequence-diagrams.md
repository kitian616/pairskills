# Sequence Diagrams Guide

This guide shows how to create effective UML sequence diagrams using Mermaid syntax with clear message flows.

## Basic Elements

### Participants

Participants appear as vertical lifelines in sequence diagrams:

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API as API Server
    participant DB as Database

    User->>Frontend: Click "Submit"
    Frontend->>API: POST /data
    API->>DB: INSERT record
    DB-->>API: Success
    API-->>Frontend: 201 Created
    Frontend-->>User: Show confirmation
```

### Message Types

```mermaid
sequenceDiagram
    participant A as Service A
    participant B as Service B

    Note over A,B: Synchronous Call
    A->>B: Sync request (solid arrow)
    B-->>A: Response (dashed arrow)

    Note over A,B: Asynchronous Message
    A--)B: Async message (open arrow)

    Note over A,B: Self Call
    A->>A: Internal method call
```

### Activation Boxes

Show when a participant is actively processing:

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant DB

    Client->>+API: GET /users
    Note over API: API is active
    API->>+DB: SELECT * FROM users
    Note over DB: DB is active
    DB-->>-API: Result set
    Note over API: API still active
    API-->>-Client: 200 OK + JSON
    Note over Client,API: Both returned to idle
```

### Grouping Participants

Use boxes to group related services:

```mermaid
sequenceDiagram
    box Frontend
        participant Browser
        participant React as React App
    end

    box Backend
        participant API
        participant DB as Database
    end

    Browser->>React: User action
    React->>API: API call
    API->>DB: Query
```

## Delta

Submit flow gains a read-through cache — sequence diagrams carry no colors, so markers do all the work:

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API as API Server
    participant Cache as "+ Cache"
    participant DB as Database

    User->>Frontend: Click "Submit"
    Frontend->>API: POST /data
    API->>Cache: "+ GET data:{id}"
    Cache-->>API: "+ miss"
    API->>DB: INSERT record
    DB-->>API: Success
    API->>Cache: "+ SET data:{id}"
    API-->>Frontend: 201 Created
    Frontend-->>User: Show confirmation
```

Ledger:

- ADDED Cache participant — read-through in front of the database
- ADDED GET/SET messages between API and Cache

## Best Practices

### Label Messages Concretely

`OrderService ->> PaymentService: POST /payments {amount: 100.00, currency: USD}`, not `send data`.

### Include HTTP Status Codes

Always show status codes for HTTP responses:

```mermaid
sequenceDiagram
    participant API
    participant Client

    Client->>+API: POST /users
    API-->>-Client: HTTP 201 Created

    Client->>+API: GET /users/123
    API-->>-Client: HTTP 200 OK

    Client->>+API: DELETE /users/123
    API-->>-Client: HTTP 204 No Content

    Client->>+API: GET /users/999
    API-->>-Client: HTTP 404 Not Found
```

### Show Timing Information

Add notes for performance-critical operations:

```mermaid
sequenceDiagram
    participant API
    participant DB as Database

    API->>+DB: Complex query
    Note over DB: Query execution: 250ms
    DB-->>-API: Result set (1000 rows)
    Note over API: Serialization: 50ms<br/>Total response time: 300ms
```

### Use Alt/Opt/Loop Fragments Sparingly

Fragments add complexity. Use them only when necessary:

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
```