# Sequence Diagrams Guide

**Version:** 1.0
**Last Updated:** 2025-01-13
**Purpose:** Document interactions between actors and system components over time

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

## Best Practices

### 1. **One Scenario Per Diagram**

 **Bad:** Mixing success and failure flows in one diagram

 **Good:** Separate diagrams for happy path and error scenarios

```mermaid
sequenceDiagram
    Note over Client,Server: Main Flow - Success Path Only
    participant Client
    participant Server

    Client->>+Server: Request
    Server-->>-Client: Success response
```

```mermaid
sequenceDiagram
    Note over Client,Server: Error Flow - Failure Path Only
    participant Client
    participant Server

    Client->>+Server: Request
    Server->>Server: Validation failed
    Server-->>-Client: 400 Bad Request
```

### 2. **Use Clear, Specific Labels**

 **Bad:** `A -> B: send data`

 **Good:** `OrderService ->> PaymentService: POST /payments {amount: 100.00, currency: USD}`

### 3. **Include HTTP Status Codes**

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

### 4. **Show Timing Information**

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

### 5. **Use Alt/Opt/Loop Fragments Sparingly**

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

### 6. **Indicate Async vs. Sync**

Use different arrow styles:

- **Solid arrow `->`**: Synchronous (waits for response)
- **Open arrow `--)`**: Asynchronous (fire and forget)
- **Dashed arrow `-->`**: Return/response

```mermaid
sequenceDiagram
    participant API
    participant Queue
    participant Worker

    API->>Queue: Sync call (wait for ACK)
    Queue-->>API: ACK
    Queue--)Worker: Async delivery (no wait)
```

### 7. **Group Related Participants**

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