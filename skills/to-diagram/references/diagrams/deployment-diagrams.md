# Deployment Diagram Guide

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

## Best Practices

### 1. Show Resource Specifications

```mermaid
graph TB
    EC2["EC2 Instance<br/>Type: t3.xlarge<br/>CPU: 4 vCPU<br/>Memory: 16GB<br/>AZ: us-east-1a"]

    RDS[("RDS PostgreSQL<br/>Instance: db.r5.2xlarge<br/>vCPU: 8<br/>RAM: 64GB<br/>Storage: 1TB SSD<br/>Multi-AZ: Yes")]
```

### 2. Indicate Network Boundaries

Use subgraphs for:
- VPCs / Virtual Networks
- Subnets (public/private)
- Security groups
- Availability zones
- Regions

### 3. Show Scaling Configuration

```mermaid
graph TB
    ASG["Auto Scaling Group<br/>Min: 2<br/>Desired: 4<br/>Max: 20<br/>Target CPU: 70%"]

    ASG -.manages.-> Instance1[Instance 1]
    ASG -.manages.-> Instance2[Instance 2]
    ASG -.manages.-> Instance3[Instance 3]
    ASG -.manages.-> Instance4[Instance 4]
```

### 4. Document Ports and Protocols

```mermaid
graph LR
    Client -->|HTTPS 443|ALB
    ALB -->|HTTP 8080|App
    App -->|PostgreSQL 5432|DB
    App -->|Redis 6379|Cache
```

### 5. Indicate High Availability

```mermaid
graph TB
    subgraph "Region: us-east-1"
        subgraph "AZ: us-east-1a"
            App1[App Server 1]
            DB1[(DB Primary)]
        end

        subgraph "AZ: us-east-1b"
            App2[App Server 2]
            DB2[(DB Standby)]
        end

        subgraph "AZ: us-east-1c"
            App3[App Server 3]
        end
    end

    LB[Load Balancer] --> App1
    LB --> App2
    LB --> App3

    App1 --> DB1
    App2 --> DB1
    App3 --> DB1

    DB1 -.replication.-> DB2
```