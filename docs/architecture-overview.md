# eShop Architecture Overview

## Introduction
eShop is a reference .NET application demonstrating modern e-commerce architecture using microservices, .NET Aspire orchestration, and cloud-native patterns. It represents the "AdventureWorks" e-commerce scenario with a complete solution stack.

## Executive Summary

### What is eShop?
- **Purpose**: Reference implementation of an e-commerce platform using modern .NET technologies
- **Architecture**: Microservices-based with service orchestration via .NET Aspire
- **Domain**: Online retail store with product catalog, shopping cart, order management, and payment processing
- **Target Framework**: .NET 10.0 (preview) with backwards compatibility considerations

### Key Business Capabilities
- **Product Management**: Catalog browsing, search, and inventory management
- **Shopping Experience**: Cart management, user authentication, and personalized recommendations
- **Order Processing**: Order placement, payment processing, and fulfillment workflow
- **Integration**: Webhook-based event notifications and external system integration
- **Mobile Access**: Cross-platform mobile application (MAUI)

## System Architecture

### High-Level Architecture
```
┌─────────────────────────────────────────────────────────────────────┐
│                        eShop Reference Application                   │
├─────────────────────────────────────────────────────────────────────┤
│  Client Applications                                                │
├─────────────────┬─────────────────┬─────────────────────────────────┤
│   Mobile App    │   Browser       │   WebhookClient                 │
│   (MAUI)       │   (Blazor)      │   (Event Consumer)              │
└─────────────────┴─────────────────┴─────────────────────────────────┘
           │               │                        │
           │               │                        │
┌─────────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                             │
├─────────────────────────────────────────────────────────────────────┤
│        Mobile BFF (YARP)           │      Web App (Blazor Server)   │
└─────────────────────────────────────────────────────────────────────┘
           │                                        │
           │                                        │
┌─────────────────────────────────────────────────────────────────────┐
│                      Microservices Layer                           │
├─────────────────┬─────────────────┬─────────────────┬───────────────┤
│  Identity API   │  Catalog API    │  Basket API     │ Ordering API  │
│  (Auth/AuthZ)   │  (Products)     │  (Shopping)     │ (Orders)      │
├─────────────────┼─────────────────┼─────────────────┼───────────────┤
│  Webhooks API   │  Order          │  Payment        │               │
│  (Events)       │  Processor      │  Processor      │               │
└─────────────────┴─────────────────┴─────────────────┴───────────────┘
           │                                        │
           │                                        │
┌─────────────────────────────────────────────────────────────────────┐
│                      Infrastructure Layer                          │
├─────────────────┬─────────────────┬─────────────────────────────────┤
│  PostgreSQL     │   Redis         │        RabbitMQ                 │
│  (Primary DB)   │   (Cache)       │     (Event Bus)                 │
├─────────────────┼─────────────────┼─────────────────────────────────┤
│   Aspire        │  OpenAI/Ollama  │    Observability               │
│ (Orchestration) │     (AI)        │  (Telemetry/Logs)               │
└─────────────────┴─────────────────┴─────────────────────────────────┘
```

## Service Details

### Core Services

#### 1. Identity API
- **Purpose**: Authentication and Authorization service
- **Technology**: IdentityServer (Duende Identity), ASP.NET Core Identity
- **Database**: PostgreSQL (identitydb)
- **Key Features**:
  - OAuth2/OpenID Connect implementation
  - User management and registration
  - Client credential management
  - JWT token issuance
  - Integration with all other services

#### 2. Catalog API
- **Purpose**: Product catalog management and search
- **Technology**: ASP.NET Core Web API, Entity Framework Core
- **Database**: PostgreSQL (catalogdb) with pgvector extension
- **Key Features**:
  - Product CRUD operations
  - Category and brand management
  - Inventory tracking with stock thresholds
  - AI-powered search with vector embeddings
  - Image management for product photos
  - RESTful API with versioning (v1, v2)

#### 3. Basket API
- **Purpose**: Shopping cart management
- **Technology**: gRPC services, ASP.NET Core
- **Database**: Redis (in-memory cache)
- **Key Features**:
  - User-specific basket persistence
  - Real-time basket updates
  - Integration with catalog for product validation
  - gRPC-based communication for high performance

#### 4. Ordering API
- **Purpose**: Order management and processing
- **Technology**: ASP.NET Core Web API, Domain-Driven Design (DDD)
- **Database**: PostgreSQL (orderingdb)
- **Key Features**:
  - Order lifecycle management
  - Domain-driven design patterns
  - Integration events for order state changes
  - Complex business rules and validations

### Supporting Services

#### 5. Payment Processor
- **Purpose**: Background payment processing
- **Type**: Hosted service (background worker)
- **Features**:
  - Asynchronous payment processing
  - Event-driven architecture
  - Integration with external payment providers

#### 6. Order Processor
- **Purpose**: Order fulfillment workflow
- **Type**: Hosted service (background worker)
- **Features**:
  - Order state management
  - Inventory reservation
  - Shipping coordination

#### 7. Webhooks API
- **Purpose**: Event notification system
- **Database**: PostgreSQL (webhooksdb)
- **Features**:
  - Webhook subscription management
  - Event delivery with retry logic
  - Integration with external systems

### Client Applications

#### Web Application (Blazor Server)
- **Technology**: Blazor Server, ASP.NET Core
- **Features**:
  - Server-side rendering
  - Real-time UI updates via SignalR
  - Responsive design
  - Authentication integration
  - AI-powered chatbot (optional)

#### Mobile Application (MAUI)
- **Technology**: .NET MAUI (Multi-platform App UI)
- **Platforms**: iOS, Android, Windows, macOS
- **Features**:
  - Cross-platform native experience
  - Offline capability considerations
  - Platform-specific features integration

## Data Architecture

### Databases
1. **PostgreSQL Cluster**: Primary data store with multiple databases
   - `identitydb`: User accounts, roles, and authentication data
   - `catalogdb`: Product catalog with vector search capabilities
   - `orderingdb`: Order management and customer data
   - `webhooksdb`: Event subscription and delivery tracking

2. **Redis**: High-performance caching and session storage
   - Shopping basket data
   - Session information
   - Caching layer for frequently accessed data

### Data Flow Patterns
1. **Command Query Responsibility Segregation (CQRS)**: Implemented in ordering service
2. **Event Sourcing**: Limited implementation for audit and integration
3. **Database per Service**: Each microservice owns its data
4. **Eventual Consistency**: Achieved through event-driven communication

## Communication Patterns

### Synchronous Communication
- **gRPC**: High-performance service-to-service communication (Basket API)
- **REST APIs**: HTTP-based APIs with OpenAPI documentation
- **Direct Database Access**: Within service boundaries only

### Asynchronous Communication
- **Event Bus (RabbitMQ)**: Domain events and integration events
- **Message Patterns**: Pub/Sub for loose coupling
- **Event Types**:
  - Order events (OrderStarted, OrderPaid, OrderShipped)
  - Inventory events (ProductStockChanged)
  - User events (UserRegistered)

## Security Architecture

### Authentication & Authorization
- **Protocol**: OAuth2 with OpenID Connect
- **Token Type**: JWT (JSON Web Tokens)
- **Scopes**: Defined per service (orders, basket, catalog)
- **Client Types**: 
  - Public (mobile app, SPA)
  - Confidential (web app, API-to-API)

### Security Measures
- HTTPS enforcement
- CORS configuration
- API key management for external integrations
- Input validation and sanitization
- Rate limiting considerations

## Infrastructure and DevOps

### Orchestration
- **.NET Aspire**: Service orchestration and configuration
- **Container Support**: Docker containerization ready
- **Cloud Native**: Azure deployment optimized

### Observability
- **Telemetry**: OpenTelemetry integration
- **Logging**: Structured logging with correlation IDs
- **Metrics**: Performance and business metrics
- **Health Checks**: Service health monitoring

### Development Experience
- **Hot Reload**: Aspire development dashboard
- **Service Discovery**: Automatic service registration
- **Configuration Management**: Centralized configuration
- **Local Development**: Single command startup (`dotnet run`)

## Technology Stack Summary

| Component | Technology | Purpose |
|-----------|------------|---------|
| **Runtime** | .NET 10.0 | Primary application platform |
| **Orchestration** | .NET Aspire | Service coordination and configuration |
| **Web Framework** | ASP.NET Core | API and web application framework |
| **UI Framework** | Blazor Server | Server-side web UI |
| **Mobile Framework** | .NET MAUI | Cross-platform mobile development |
| **Authentication** | Duende IdentityServer | OAuth2/OpenID Connect provider |
| **Primary Database** | PostgreSQL | Relational data storage |
| **Vector Database** | pgvector | AI/ML embeddings storage |
| **Cache/Session** | Redis | In-memory data store |
| **Message Bus** | RabbitMQ | Asynchronous messaging |
| **API Gateway** | YARP | Reverse proxy and API gateway |
| **AI Integration** | OpenAI/Ollama | Large language model integration |

## Key Design Principles

1. **Domain-Driven Design**: Services organized around business domains
2. **Microservices Architecture**: Independent, loosely-coupled services
3. **Event-Driven Architecture**: Asynchronous communication via events
4. **API-First Design**: Well-defined service contracts
5. **Cloud-Native**: Designed for containerized, cloud deployment
6. **Observability-First**: Built-in monitoring and diagnostics
7. **Developer Experience**: Optimized for productivity and maintainability

This architecture provides a comprehensive foundation for modern e-commerce applications while demonstrating best practices in .NET development and microservices design.