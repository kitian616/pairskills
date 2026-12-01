# Architecture Diagrams Guide

**Version:** 1.0
**Last Updated:** 2025-01-13
**Diagram Types:** C4 Model, Component, Layered, Microservices, Event-Driven

This guide shows how to create effective architecture diagrams using Mermaid syntax with high-contrast styling.

## C4 Model Diagrams

The **C4 model** provides hierarchical views of system architecture at four levels of abstraction. We'll focus on the first three levels (Context, Container, Component) as these are most commonly used.

### Level 1: Context Diagram

**Purpose:** Show the system boundary and how it fits in its environment.

**Include:**
- Your system (single box)
- Users/personas interacting with the system
- External systems your system depends on
- Relationships and protocols

**Pattern - E-commerce System Context:**

```mermaid
graph TB
    Customer([Customer])
    Admin([Admin User])

    subgraph "System Boundary"
        EcommSystem[E-commerce Platform]
    end

    PaymentGateway[Stripe Payment Gateway]
    EmailService[SendGrid Email Service]
    Analytics[Google Analytics]
    InventorySystem[Legacy Inventory System<br/>SOAP API]

    Customer -->|Browse products<br/>Place orders<br/>Track shipments|EcommSystem
    Admin -->|Manage products<br/>View reports|EcommSystem

    EcommSystem -->|Process payments<br/>HTTPS REST|PaymentGateway
    EcommSystem -->|Send order confirmations<br/>SMTP|EmailService
    EcommSystem -->|Track user behavior<br/>JavaScript SDK|Analytics
    EcommSystem -->|Check stock levels<br/>Update inventory<br/>SOAP/XML|InventorySystem

    PaymentGateway -->|Payment webhooks|EcommSystem

    classDef systemBoundary fill:#4ECDC4,stroke:#0B7285,color:#fff
    classDef external fill:#A8DADC,stroke:#1864AB,color:#000
    classDef user fill:#FFE66D,stroke:#F08C00,color:#000

    class EcommSystem systemBoundary
    class PaymentGateway,EmailService,Analytics,InventorySystem external
    class Customer,Admin user
```

**Key Characteristics:**
- Single box for your entire system
- Clear system boundary
- All external actors and systems shown
- Communication protocols labeled

### Level 2: Container Diagram

**Purpose:** Show the major runtime containers (applications, databases, services) that make up the system.

**Include:**
- Web applications, mobile apps, SPAs
- Backend services (APIs, workers)
- Databases (SQL, NoSQL, cache)
- Message queues, event streams
- Technology stack for each container

**Pattern - E-commerce Containers:**

```mermaid
graph TB
    Customer([Customer<br/>Web/Mobile])
    Admin([Admin<br/>Web Browser])

    subgraph "E-commerce Platform"
        direction TB

        WebApp[Web Application<br/>React SPA<br/>Port 3000]
        AdminApp[Admin Portal<br/>React + Material UI<br/>Port 3001]

        APIGateway[API Gateway<br/>Kong/nginx<br/>Port 8080]

        subgraph "Backend Services"
            ProductAPI[Product Service<br/>Node.js/Express<br/>Port 8081]
            OrderAPI[Order Service<br/>Java/Spring Boot<br/>Port 8082]
            UserAPI[User Service<br/>Python/FastAPI<br/>Port 8083]
            PaymentAPI[Payment Service<br/>Go<br/>Port 8084]
        end

        subgraph "Data Layer"
            ProductDB[(Product DB<br/>PostgreSQL)]
            OrderDB[(Order DB<br/>PostgreSQL)]
            UserDB[(User DB<br/>MySQL)]
            SessionCache[(Session Cache<br/>Redis)]
        end

        MessageQueue[Message Queue<br/>RabbitMQ]
        BackgroundWorker[Background Worker<br/>Python/Celery]
    end

    ExtPayment[Stripe API]
    ExtEmail[SendGrid]
    ExtInventory[Legacy Inventory]

    Customer -->|HTTPS/443|WebApp
    Admin -->|HTTPS/443|AdminApp

    WebApp -->|REST API<br/>HTTPS/8080|APIGateway
    AdminApp -->|REST API<br/>HTTPS/8080|APIGateway

    APIGateway -->|Route requests|ProductAPI
    APIGateway -->|Route requests|OrderAPI
    APIGateway -->|Route requests|UserAPI
    APIGateway -->|Route requests|PaymentAPI

    ProductAPI --> ProductDB
    OrderAPI --> OrderDB
    UserAPI --> UserDB
    UserAPI --> SessionCache

    OrderAPI -->|Publish events<br/>AMQP|MessageQueue
    PaymentAPI -->|Publish events|MessageQueue
    MessageQueue -->|Subscribe|BackgroundWorker

    PaymentAPI -->|HTTPS|ExtPayment
    BackgroundWorker -->|HTTPS|ExtEmail
    BackgroundWorker -->|SOAP|ExtInventory

    classDef frontend fill:#FFE66D,stroke:#F08C00,color:#000
    classDef gateway fill:#F38181,stroke:#C92A2A,color:#fff
    classDef service fill:#4ECDC4,stroke:#0B7285,color:#fff
    classDef database fill:#A8DADC,stroke:#1864AB,color:#000
    classDef messaging fill:#95E1D3,stroke:#087F5B,color:#000
    classDef external fill:#D4A5A5,stroke:#7D4E57,color:#fff

    class WebApp,AdminApp frontend
    class APIGateway gateway
    class ProductAPI,OrderAPI,UserAPI,PaymentAPI,BackgroundWorker service
    class ProductDB,OrderDB,UserDB,SessionCache database
    class MessageQueue messaging
    class ExtPayment,ExtEmail,ExtInventory external
```

**Technology Stack Labels:**
Always include:
- Programming language/framework
- Port numbers (if relevant)
- Database technology
- Communication protocols

### Level 3: Component Diagram

**Purpose:** Zoom into a single container to show its internal components and their relationships.

**Include:**
- Major modules/components within the container
- Component responsibilities
- Interfaces between components
- Dependencies (internal and external)

**Pattern - Product Service Components:**

```mermaid
graph TB
    APIGateway[API Gateway]
    ProductDB[(Product DB)]
    SearchEngine[Elasticsearch]
    ImageStorage[S3 Image Storage]
    CacheLayer[(Redis Cache)]

    subgraph "Product Service Container - Node.js/Express"
        direction TB

        subgraph "API Layer"
            ProductController[Product Controller<br/>Express routes<br/>Validation middleware]
            SearchController[Search Controller<br/>Full-text search endpoints]
            CategoryController[Category Controller<br/>Category management]
        end

        subgraph "Business Logic"
            ProductService[Product Service<br/>CRUD operations<br/>Business rules]
            SearchService[Search Service<br/>Indexing, querying]
            CategoryService[Category Service<br/>Hierarchy management]
            PricingService[Pricing Service<br/>Price calculation<br/>Discount rules]
        end

        subgraph "Data Access"
            ProductRepo[Product Repository<br/>SQL queries<br/>ORM: Sequelize]
            SearchRepo[Search Repository<br/>Elasticsearch client]
            CacheRepo[Cache Repository<br/>Redis client<br/>TTL: 5 min]
        end

        subgraph "Domain Model"
            Product[Product Entity]
            Category[Category Entity]
            Price[Price Entity]
        end
    end

    APIGateway -->|HTTP Request|ProductController
    APIGateway -->|HTTP Request|SearchController
    APIGateway -->|HTTP Request|CategoryController

    ProductController --> ProductService
    SearchController --> SearchService
    CategoryController --> CategoryService

    ProductService --> PricingService
    ProductService --> ProductRepo
    ProductService --> CacheRepo
    SearchService --> SearchRepo
    CategoryService --> ProductRepo

    ProductRepo --> Product
    ProductRepo --> Category
    PricingService --> Price

    ProductRepo --> ProductDB
    SearchRepo --> SearchEngine
    CacheRepo --> CacheLayer
    ProductService --> ImageStorage

    classDef controller fill:#FF6B6B,stroke:#C92A2A,color:#fff
    classDef service fill:#4ECDC4,stroke:#0B7285,color:#fff
    classDef repo fill:#95E1D3,stroke:#087F5B,color:#000
    classDef model fill:#FFE66D,stroke:#F08C00,color:#000
    classDef external fill:#A8DADC,stroke:#1864AB,color:#000

    class ProductController,SearchController,CategoryController controller
    class ProductService,SearchService,CategoryService,PricingService service
    class ProductRepo,SearchRepo,CacheRepo repo
    class Product,Category,Price model
    class ProductDB,SearchEngine,ImageStorage,CacheLayer,APIGateway external
```

**Component Naming Convention:**
- Controllers: Handle HTTP requests/responses
- Services: Business logic and orchestration
- Repositories: Data access abstraction
- Entities/Models: Domain objects

## Best Practices

### 1. **Choose the Right Abstraction Level**

| Too High Level |  | Just Right |  | Too Detailed |  |
|----------------|---|------------|---|--------------|---|
| "The system" | | "API Gateway → Services → Databases" | | "UserController.getUser() → UserService.findById()" | |

### 2. **Label Communication Protocols**

Always specify:
- Protocol: HTTPS, gRPC, AMQP
- Port: :8080, :5432
- Format: JSON, Protobuf, XML
- Pattern: Sync/Async, Request/Response, Pub/Sub

### 3. **Show Boundaries Clearly**

Use subgraphs to indicate:
- System boundaries
- Trust boundaries (DMZ, internal network)
- Deployment boundaries (different servers/clusters)
- Team boundaries (who owns what)

### 4. **Indicate Technology Choices**

```mermaid
graph TB
    Service[Order Service<br/>Java 17<br/>Spring Boot 3.2<br/>Port 8080]
    Database[(PostgreSQL 15<br/>Primary + 2 Replicas<br/>Connection Pool: 20)]
```

### 5. **Document Key Decisions**

Add notes for architectural decisions:

```mermaid
graph TB
    A[Service A]
    B[Service B]

    A -->|Async via Kafka|B

    Note1[Decision: Use async messaging<br/>to decouple services and improve<br/>resilience. Eventual consistency OK.]

    style Note1 fill:#FFF9C4,stroke:#F9A825,color:#000
```
