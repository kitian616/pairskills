# Deployment Diagrams Guide

Deployment diagrams visualize infrastructure, server architecture, network topology, and how software components are deployed across physical or cloud resources.

## Basic Syntax

### Simple Deployment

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

    classDef client fill:#FFE4B5,stroke:#333,stroke-width:2px,color:black
    classDef loadbalancer fill:#87CEEB,stroke:#333,stroke-width:2px,color:darkblue
    classDef appServer fill:#90EE90,stroke:#333,stroke-width:2px,color:darkgreen
    classDef database fill:#E6E6FA,stroke:#333,stroke-width:2px,color:darkblue

    class Client client
    class LB loadbalancer
    class App1,App2 appServer
    class DB,Cache database
```
