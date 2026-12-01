# Deployment Diagrams Guide

Deployment diagrams visualize infrastructure, server architecture, network topology, and how software components are deployed across physical or cloud resources.

## Basic Syntax

```mermaid
graph TB
    subgraph "Production Environment"
        LB[Load Balancer<br/> NGINX]
        subgraph "Application Tier"
            App1[App Server 1<br/> Node.js]
            App2[App Server 2<br/> Node.js]
        end
        subgraph "Data Tier"
            DB[(Database<br/> PostgreSQL)]
            Cache[(Cache<br/> Redis)]
        end
    end

    Client[Client] --> LB
    LB --> App1
    LB --> App2
    App1 --> DB
    App1 --> Cache
    App2 --> DB
    App2 --> Cache
```

## Delta

The same deployment after a traffic-growth and HA change:

```mermaid
flowchart TB
    Client[Client]

    subgraph "Production Environment"
        LB[Load Balancer<br/> NGINX]
        subgraph "Application Tier"
            App1[App Server 1<br/> Node.js]
            App2[App Server 2<br/> Node.js]
            App3["+ App Server 3<br/> Node.js"]
        end
        subgraph "Data Tier"
            DB[(Database<br/> PostgreSQL)]
            Replica["+ DB Replica"]
            Cache[("Δ Cache<br/> Redis")]
        end
    end

    Client --> LB
    LB --> App1
    LB --> App2
    LB --> App3
    App1 --> DB
    App1 --> Cache
    App2 --> DB
    App2 --> Cache
    App3 --> DB
    App3 --> Cache
    DB -.replication.-> Replica

    classDef added stroke:#57AB5A,stroke-width:2px
    classDef changed stroke:#DAAA3F,stroke-width:2px

    class App3,Replica added
    class Cache changed
```

Ledger:

- ADDED App Server 3 — traffic growth
- ADDED DB Replica — read scaling and failover
- CHANGED Cache: single node → cluster mode
