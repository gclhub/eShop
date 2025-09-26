# eShop Architecture Diagrams

## Service Architecture Overview

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[WebApp<br/>Blazor Server]
        WHC[WebhookClient<br/>Blazor Server]
        MOB[Mobile App<br/>via BFF]
    end

    subgraph "API Gateway Layer"
        BFF[Mobile BFF<br/>YARP Proxy]
    end

    subgraph "Application Services"
        IDS[Identity.API<br/>OAuth2/OIDC]
        CAT[Catalog.API<br/>Product Management]
        BSK[Basket.API<br/>Shopping Cart<br/>gRPC]
        ORD[Ordering.API<br/>Order Management]
        WHK[Webhooks.API<br/>Notifications]
    end

    subgraph "Background Services"
        ORP[OrderProcessor<br/>Background Service]
        PAY[PaymentProcessor<br/>Background Service]
    end

    subgraph "Data Layer"
        PG1[(PostgreSQL<br/>Identity DB)]
        PG2[(PostgreSQL<br/>Catalog DB<br/>+pgvector)]
        PG3[(PostgreSQL<br/>Ordering DB)]
        PG4[(PostgreSQL<br/>Webhooks DB)]
        RED[(Redis<br/>Basket Cache)]
    end

    subgraph "Infrastructure"
        RMQ[RabbitMQ<br/>Event Bus]
        ASP[.NET Aspire<br/>Orchestrator]
    end

    subgraph "AI Services"
        OAI[OpenAI API]
        OLL[Ollama<br/>Local AI]
    end

    %% Client connections
    WEB --> IDS
    WEB --> CAT
    WEB --> BSK
    WEB --> ORD
    WHC --> WHK
    MOB --> BFF
    BFF --> CAT
    BFF --> ORD
    BFF --> IDS

    %% Service connections
    IDS --> PG1
    CAT --> PG2
    CAT --> RMQ
    CAT --> OAI
    CAT --> OLL
    BSK --> RED
    BSK --> RMQ
    ORD --> PG3
    ORD --> RMQ
    WHK --> PG4
    WHK --> RMQ

    %% Background services
    ORP --> RMQ
    ORP --> PG3
    PAY --> RMQ

    %% Aspire orchestration
    ASP -.-> IDS
    ASP -.-> CAT
    ASP -.-> BSK
    ASP -.-> ORD
    ASP -.-> WHK
    ASP -.-> ORP
    ASP -.-> PAY
    ASP -.-> WEB
    ASP -.-> WHC
    ASP -.-> BFF
```

## Data Flow Architecture

```mermaid
sequenceDiagram
    participant U as User
    participant W as WebApp
    participant I as Identity.API
    participant C as Catalog.API
    participant B as Basket.API
    participant O as Ordering.API
    participant R as RabbitMQ
    participant OP as OrderProcessor
    participant PP as PaymentProcessor

    %% Authentication Flow
    U->>W: Access Application
    W->>I: Redirect to Login
    I->>U: Present Login Form
    U->>I: Submit Credentials
    I->>W: Return JWT Token
    
    %% Shopping Flow
    U->>W: Browse Products
    W->>C: Get Product Catalog
    C->>W: Return Products
    
    U->>W: Add to Cart
    W->>B: Add Item (gRPC)
    B->>W: Confirm Addition
    
    %% Order Flow
    U->>W: Checkout
    W->>O: Create Order
    O->>R: Publish OrderCreated Event
    R->>OP: Process Order
    R->>PP: Process Payment
    PP->>R: Payment Completed
    R->>O: Update Order Status
    O->>W: Order Confirmation
```

## Event-Driven Architecture

```mermaid
graph LR
    subgraph "Event Publishers"
        CAT[Catalog.API]
        BSK[Basket.API]
        ORD[Ordering.API]
        WHK[Webhooks.API]
    end

    subgraph "Event Bus"
        RMQ[RabbitMQ<br/>Message Broker]
    end

    subgraph "Event Subscribers"
        ORP[OrderProcessor]
        PAY[PaymentProcessor]
        WHC[WebhookClient]
    end

    subgraph "Integration Events"
        E1[OrderCreated]
        E2[OrderStatusChanged]
        E3[PaymentProcessed]
        E4[StockConfirmed]
        E5[WebhookTriggered]
    end

    CAT --> RMQ
    BSK --> RMQ
    ORD --> RMQ
    WHK --> RMQ

    RMQ --> ORP
    RMQ --> PAY
    RMQ --> WHC

    RMQ -.-> E1
    RMQ -.-> E2
    RMQ -.-> E3
    RMQ -.-> E4
    RMQ -.-> E5
```

## Security Architecture

```mermaid
graph TB
    subgraph "Authentication Layer"
        IDS[Identity Server<br/>Duende IdentityServer]
        subgraph "Identity Store"
            USR[(User Store<br/>PostgreSQL)]
            CLI[(Client Store<br/>In-Memory)]
        end
    end

    subgraph "Authorization Layer"
        subgraph "API Services"
            CAT[Catalog.API]
            BSK[Basket.API]
            ORD[Ordering.API]
            WHK[Webhooks.API]
        end
    end

    subgraph "Client Applications"
        WEB[WebApp]
        WHC[WebhookClient]
        MOB[Mobile via BFF]
    end

    %% Authentication Flow
    WEB --> IDS
    WHC --> IDS
    MOB --> IDS
    IDS --> USR
    IDS --> CLI

    %% Authorization Flow
    WEB -.->|JWT Bearer Token| CAT
    WEB -.->|JWT Bearer Token| BSK
    WEB -.->|JWT Bearer Token| ORD
    WHC -.->|JWT Bearer Token| WHK
    MOB -.->|JWT Bearer Token| CAT
    MOB -.->|JWT Bearer Token| ORD

    %% Token Validation
    CAT -.->|Validate Token| IDS
    BSK -.->|Validate Token| IDS
    ORD -.->|Validate Token| IDS
    WHK -.->|Validate Token| IDS
```

## Database Architecture

```mermaid
erDiagram
    %% Identity Database
    USERS {
        string Id PK
        string UserName
        string Email
        string PasswordHash
        datetime CreatedAt
    }
    
    ROLES {
        string Id PK
        string Name
        string Description
    }
    
    USER_ROLES {
        string UserId FK
        string RoleId FK
    }
    
    %% Catalog Database
    CATALOG_ITEMS {
        int Id PK
        string Name
        string Description
        decimal Price
        string PictureUri
        int CatalogTypeId FK
        int CatalogBrandId FK
        vector Embedding
    }
    
    CATALOG_TYPES {
        int Id PK
        string Type
    }
    
    CATALOG_BRANDS {
        int Id PK
        string Brand
    }
    
    %% Ordering Database
    ORDERS {
        int Id PK
        string UserId
        datetime OrderDate
        string OrderStatus
        decimal Total
    }
    
    ORDER_ITEMS {
        int Id PK
        int OrderId FK
        int ProductId
        string ProductName
        decimal UnitPrice
        int Units
    }
    
    %% Webhooks Database
    WEBHOOKS {
        int Id PK
        string Url
        string Event
        string Token
        boolean IsActive
    }
    
    WEBHOOK_DELIVERIES {
        int Id PK
        int WebhookId FK
        datetime DeliveryTime
        string Status
        string Response
    }

    %% Relationships
    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned
    CATALOG_TYPES ||--o{ CATALOG_ITEMS : categorizes
    CATALOG_BRANDS ||--o{ CATALOG_ITEMS : brands
    ORDERS ||--o{ ORDER_ITEMS : contains
    WEBHOOKS ||--o{ WEBHOOK_DELIVERIES : delivers
```

## Deployment Architecture

```mermaid
graph TB
    subgraph "Development Environment"
        subgraph "Local Docker Containers"
            DC1[PostgreSQL Container]
            DC2[Redis Container]
            DC3[RabbitMQ Container]
        end
        
        subgraph ".NET Aspire Host"
            AH[eShop.AppHost]
            subgraph "Local Services"
                LS1[Identity.API]
                LS2[Catalog.API]
                LS3[Basket.API]
                LS4[Ordering.API]
                LS5[Webhooks.API]
                LS6[WebApp]
            end
        end
    end

    subgraph "Production Environment (Azure)"
        subgraph "Azure Container Apps"
            ACA1[Identity Service]
            ACA2[Catalog Service]
            ACA3[Basket Service]
            ACA4[Ordering Service]
            ACA5[Webhook Service]
            ACA6[Web Application]
        end
        
        subgraph "Azure Services"
            APS[Azure Database for PostgreSQL]
            ARC[Azure Cache for Redis]
            ASB[Azure Service Bus]
            AKV[Azure Key Vault]
            ALA[Azure Log Analytics]
        end
    end

    %% Local connections
    AH --> LS1
    AH --> LS2
    AH --> LS3
    AH --> LS4
    AH --> LS5
    AH --> LS6
    
    LS1 --> DC1
    LS2 --> DC1
    LS4 --> DC1
    LS5 --> DC1
    LS3 --> DC2
    LS1 --> DC3
    LS2 --> DC3
    LS3 --> DC3
    LS4 --> DC3
    LS5 --> DC3

    %% Production connections
    ACA1 --> APS
    ACA2 --> APS
    ACA4 --> APS
    ACA5 --> APS
    ACA3 --> ARC
    ACA1 --> ASB
    ACA2 --> ASB
    ACA3 --> ASB
    ACA4 --> ASB
    ACA5 --> ASB
    
    ACA1 --> AKV
    ACA2 --> AKV
    ACA3 --> AKV
    ACA4 --> AKV
    ACA5 --> AKV
    ACA6 --> AKV
    
    ACA1 --> ALA
    ACA2 --> ALA
    ACA3 --> ALA
    ACA4 --> ALA
    ACA5 --> ALA
    ACA6 --> ALA
```

## Component Architecture

```mermaid
graph TB
    subgraph "Shared Components"
        subgraph "eShop.ServiceDefaults"
            SD1[Authentication Extensions]
            SD2[Configuration Extensions]
            SD3[OpenAPI Extensions]
            SD4[HTTP Client Extensions]
        end
        
        subgraph "EventBus"
            EB1[Event Bus Abstractions]
            EB2[Integration Event]
            EB3[Event Handler]
        end
        
        subgraph "EventBusRabbitMQ"
            EBR1[RabbitMQ Implementation]
            EBR2[Connection Factory]
            EBR3[Message Serialization]
        end
        
        subgraph "WebAppComponents"
            WAC1[Blazor Components]
            WAC2[Shared UI Elements]
            WAC3[Form Components]
        end
    end

    subgraph "Domain Layer"
        subgraph "Ordering.Domain"
            OD1[Aggregate Roots]
            OD2[Domain Events]
            OD3[Value Objects]
            OD4[Domain Services]
        end
    end

    subgraph "Infrastructure Layer"
        subgraph "Ordering.Infrastructure"
            OI1[Entity Framework Context]
            OI2[Repository Implementations]
            OI3[Integration Event Log]
            OI4[Migrations]
        end
        
        subgraph "IntegrationEventLogEF"
            IEL1[Event Log Context]
            IEL2[Event Log Service]
            IEL3[Transaction Behavior]
        end
    end

    %% Dependencies
    SD1 --> EB1
    SD1 --> EBR1
    EBR1 --> EB1
    OI1 --> OD1
    OI2 --> OD1
    OI3 --> IEL1
    WAC1 --> SD1
```

These diagrams provide a comprehensive view of the eShop architecture from multiple perspectives, helping developers understand the system's structure, data flow, security model, and deployment patterns.