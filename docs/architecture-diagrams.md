# eShop Architecture Diagrams

This document contains detailed architecture diagrams for the eShop reference application.

## High-Level System Architecture

```mermaid
graph TB
    subgraph "Client Applications"
        MA[Mobile App<br/>MAUI]
        WB[Web Browser<br/>Blazor Server]
        WC[Webhook Client<br/>Event Consumer]
    end

    subgraph "API Gateway Layer"
        BFF[Mobile BFF<br/>YARP Proxy]
        WA[Web App<br/>Blazor Server]
    end

    subgraph "Microservices"
        IA[Identity API<br/>IdentityServer]
        CA[Catalog API<br/>Products & Search]
        BA[Basket API<br/>gRPC Shopping Cart]
        OA[Ordering API<br/>Order Management]
        WHA[Webhooks API<br/>Event Notifications]
        OP[Order Processor<br/>Background Service]
        PP[Payment Processor<br/>Background Service]
    end

    subgraph "Data Layer"
        PG[(PostgreSQL<br/>Multiple Databases)]
        RD[(Redis<br/>Cache & Sessions)]
        RMQ[(RabbitMQ<br/>Event Bus)]
    end

    subgraph "External Services"
        AI[OpenAI/Ollama<br/>AI Services]
        OBS[Observability<br/>Telemetry & Logs]
    end

    subgraph "Orchestration"
        ASP[.NET Aspire<br/>Service Orchestration]
    end

    %% Client connections
    MA --> BFF
    WB --> WA
    WC --> WHA

    %% API Gateway connections
    BFF --> CA
    BFF --> OA
    BFF --> IA
    WA --> BA
    WA --> CA
    WA --> OA

    %% Service dependencies
    IA --> PG
    CA --> PG
    CA --> AI
    BA --> RD
    OA --> PG
    WHA --> PG
    
    %% Event bus connections
    OA --> RMQ
    BA --> RMQ
    OP --> RMQ
    PP --> RMQ
    WHA --> RMQ

    %% Orchestration
    ASP -.-> IA
    ASP -.-> CA
    ASP -.-> BA
    ASP -.-> OA
    ASP -.-> WHA
    ASP -.-> WA
    ASP -.-> BFF

    %% Monitoring
    IA --> OBS
    CA --> OBS
    BA --> OBS
    OA --> OBS

    classDef client fill:#e1f5fe
    classDef gateway fill:#f3e5f5
    classDef service fill:#e8f5e8
    classDef data fill:#fff3e0
    classDef external fill:#fce4ec
    classDef orchestration fill:#f1f8e9

    class MA,WB,WC client
    class BFF,WA gateway
    class IA,CA,BA,OA,WHA,OP,PP service
    class PG,RD,RMQ data
    class AI,OBS external
    class ASP orchestration
```

## Service Communication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant W as WebApp
    participant I as Identity API
    participant C as Catalog API
    participant B as Basket API
    participant O as Ordering API
    participant E as Event Bus
    participant P as Payment Processor

    Note over U,P: User Shopping Journey

    U->>W: Browse products
    W->>I: Authenticate user
    I->>W: JWT token
    W->>C: Get catalog items
    C->>W: Product list

    U->>W: Add item to basket
    W->>B: Add item (gRPC)
    B->>W: Updated basket

    U->>W: Checkout
    W->>B: Get basket items
    B->>W: Basket data
    W->>O: Create order
    O->>E: OrderStarted event
    E->>B: Clear basket
    E->>P: Process payment
    P->>E: Payment result
    E->>O: Update order status
    O->>W: Order confirmation
    W->>U: Success page
```

## Data Architecture

```mermaid
erDiagram
    %% Identity Database
    AspNetUsers {
        string Id PK
        string UserName
        string Email
        string PasswordHash
        datetime CreatedDate
    }

    %% Catalog Database
    CatalogItems {
        int Id PK
        string Name
        string Description
        decimal Price
        int AvailableStock
        int CatalogTypeId FK
        int CatalogBrandId FK
        vector Embedding
    }

    CatalogTypes {
        int Id PK
        string Type
    }

    CatalogBrands {
        int Id PK
        string Brand
    }

    %% Ordering Database
    Orders {
        int Id PK
        string BuyerId FK
        datetime OrderDate
        string OrderStatus
        decimal Total
        string PaymentMethodId
    }

    OrderItems {
        int Id PK
        int OrderId FK
        int ProductId
        string ProductName
        decimal UnitPrice
        int Units
    }

    Buyers {
        string Id PK
        string IdentityGuid
        string Name
    }

    PaymentMethods {
        int Id PK
        string BuyerId FK
        string CardType
        string Alias
        string CardNumber
    }

    %% Webhooks Database
    Webhooks {
        int Id PK
        string Url
        string Event
        string ContentType
        boolean IsActive
    }

    WebhookRequests {
        int Id PK
        int WebhookId FK
        string Body
        string Result
        datetime Date
    }

    %% Relationships
    CatalogItems ||--|| CatalogTypes : belongs_to
    CatalogItems ||--|| CatalogBrands : belongs_to
    Orders ||--|| Buyers : placed_by
    Orders ||--o{ OrderItems : contains
    Buyers ||--o{ PaymentMethods : has
    Webhooks ||--o{ WebhookRequests : generates
```

## Event-Driven Architecture

```mermaid
graph LR
    subgraph "Publishers"
        OA[Ordering API]
        CA[Catalog API]
        PA[Payment API]
    end

    subgraph "Event Bus (RabbitMQ)"
        E1[OrderStarted]
        E2[OrderStatusChanged]
        E3[ProductPriceChanged]
        E4[PaymentProcessed]
    end

    subgraph "Subscribers"
        BA[Basket API]
        WHA[Webhooks API]
        OP[Order Processor]
        WA[Web App]
    end

    %% Event publishing
    OA --> E1
    OA --> E2
    CA --> E3
    PA --> E4

    %% Event consumption
    E1 --> BA
    E1 --> OP
    E2 --> WHA
    E2 --> WA
    E3 --> BA
    E4 --> OP

    classDef publisher fill:#ffeb3b
    classDef event fill:#4caf50
    classDef subscriber fill:#2196f3

    class OA,CA,PA publisher
    class E1,E2,E3,E4 event
    class BA,WHA,OP,WA subscriber
```

## Security Architecture

```mermaid
graph TB
    subgraph "Client Tier"
        WEB[Web Browser]
        MOB[Mobile App]
        EXT[External System]
    end

    subgraph "Security Tier"
        IDS[IdentityServer<br/>OAuth2 Provider]
        GW[API Gateway<br/>YARP]
    end

    subgraph "Application Tier"
        API1[Catalog API]
        API2[Basket API]
        API3[Ordering API]
        API4[Webhooks API]
    end

    subgraph "Data Tier"
        DB[(Secured Databases)]
        CACHE[(Redis Cache)]
    end

    %% Authentication Flow
    WEB --> IDS
    MOB --> IDS
    EXT --> IDS
    
    %% Token-based access
    WEB -.->|JWT Bearer| GW
    MOB -.->|JWT Bearer| GW
    EXT -.->|Client Credentials| API4

    %% Internal routing
    GW --> API1
    GW --> API2
    GW --> API3

    %% Data access
    API1 --> DB
    API2 --> CACHE
    API3 --> DB
    API4 --> DB

    %% Security annotations
    IDS -.->|Validates tokens| API1
    IDS -.->|Validates tokens| API2
    IDS -.->|Validates tokens| API3

    classDef client fill:#e3f2fd
    classDef security fill:#fff3e0
    classDef api fill:#e8f5e8
    classDef data fill:#fce4ec

    class WEB,MOB,EXT client
    class IDS,GW security
    class API1,API2,API3,API4 api
    class DB,CACHE data
```

## Deployment Architecture (Azure)

```mermaid
graph TB
    subgraph "Azure Front Door"
        AFD[Global Load Balancer<br/>WAF & DDoS Protection]
    end

    subgraph "Azure Container Apps Environment"
        subgraph "Web Tier"
            WA[Web App<br/>Blazor Server]
            BFF[Mobile BFF<br/>YARP]
        end

        subgraph "API Tier"
            IA[Identity API]
            CA[Catalog API]
            BA[Basket API]
            OA[Ordering API]
            WHA[Webhooks API]
        end

        subgraph "Background Services"
            OP[Order Processor]
            PP[Payment Processor]
        end
    end

    subgraph "Azure Data Services"
        PSQL[(Azure PostgreSQL<br/>Flexible Server)]
        REDIS[(Azure Cache<br/>for Redis)]
        SB[(Azure Service Bus<br/>Premium)]
    end

    subgraph "Azure AI Services"
        AOAI[Azure OpenAI<br/>GPT-4]
        SEARCH[Azure AI Search<br/>Vector Search)]
    end

    subgraph "Monitoring & Security"
        AI[Application Insights<br/>Telemetry]
        KV[Azure Key Vault<br/>Secrets]
        LA[Log Analytics<br/>Centralized Logs]
    end

    %% Traffic flow
    AFD --> WA
    AFD --> BFF

    %% Internal connections
    WA --> IA
    WA --> CA
    WA --> BA
    WA --> OA
    BFF --> CA
    BFF --> OA

    %% Data connections
    IA --> PSQL
    CA --> PSQL
    CA --> AOAI
    CA --> SEARCH
    BA --> REDIS
    OA --> PSQL
    WHA --> PSQL

    %% Event bus
    OA --> SB
    BA --> SB
    OP --> SB
    PP --> SB

    %% Monitoring
    WA --> AI
    CA --> AI
    BA --> AI
    OA --> AI

    %% Security
    IA --> KV
    CA --> KV
    OA --> KV

    classDef frontend fill:#e1f5fe
    classDef compute fill:#e8f5e8
    classDef data fill:#fff3e0
    classDef ai fill:#f3e5f5
    classDef monitoring fill:#fce4ec

    class AFD,WA,BFF frontend
    class IA,CA,BA,OA,WHA,OP,PP compute
    class PSQL,REDIS,SB data
    class AOAI,SEARCH ai
    class AI,KV,LA monitoring
```

## Performance and Scalability Patterns

```mermaid
graph TB
    subgraph "Caching Strategy"
        L1[L1: Memory Cache<br/>Per Service]
        L2[L2: Redis<br/>Distributed Cache]
        L3[L3: CDN<br/>Static Assets]
    end

    subgraph "Database Optimization"
        RR[Read Replicas<br/>Query Distribution]
        CP[Connection Pooling<br/>Resource Management]
        IDX[Indexes & Partitioning<br/>Query Performance]
    end

    subgraph "Resilience Patterns"
        CB[Circuit Breaker<br/>Fault Tolerance]
        RT[Retry Policies<br/>Transient Failures]
        BH[Bulkhead<br/>Resource Isolation]
    end

    subgraph "Scaling Patterns"
        HPA[Horizontal Pod Autoscaler<br/>Dynamic Scaling]
        LB[Load Balancing<br/>Traffic Distribution]
        MQ[Message Queues<br/>Async Processing]
    end

    classDef caching fill:#e8f5e8
    classDef database fill:#fff3e0
    classDef resilience fill:#fce4ec
    classDef scaling fill:#e3f2fd

    class L1,L2,L3 caching
    class RR,CP,IDX database
    class CB,RT,BH resilience
    class HPA,LB,MQ scaling
```

These diagrams provide a comprehensive view of the eShop architecture from multiple perspectives, helping developers understand the system's structure, data flow, security model, and deployment patterns.