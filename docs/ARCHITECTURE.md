# eShop Architecture Overview

## Executive Summary

The eShop reference application is a modern .NET 9 microservices-based e-commerce platform demonstrating cloud-native patterns using .NET Aspire for service orchestration. The application implements a distributed architecture with clear separation of concerns, leveraging containerization, event-driven communication, and modern authentication patterns.

## Architecture Overview

### High-Level Architecture

The eShop application follows a **microservices architecture pattern** with the following key characteristics:

- **Service-Oriented Design**: Independent, loosely-coupled services
- **Event-Driven Communication**: Asynchronous messaging via RabbitMQ
- **Containerized Deployment**: Docker containers with .NET Aspire orchestration
- **Distributed Data Management**: Database-per-service pattern
- **API Gateway Pattern**: YARP (Yet Another Reverse Proxy) for mobile BFF
- **Authentication & Authorization**: Centralized identity service using Duende IdentityServer

### Core Services

#### 1. **Identity.API** 
- **Purpose**: Centralized authentication and authorization
- **Technology**: Duende IdentityServer 7.1.1, ASP.NET Core Identity
- **Database**: PostgreSQL
- **Key Features**:
  - OAuth 2.0 / OpenID Connect
  - JWT token generation
  - User management
  - Client application registration

#### 2. **Catalog.API**
- **Purpose**: Product catalog management
- **Technology**: ASP.NET Core Web API, Entity Framework Core
- **Database**: PostgreSQL with pgvector extension for AI features
- **Key Features**:
  - Product management
  - Category management
  - AI-powered product search (OpenAI/Ollama integration)
  - API versioning support

#### 3. **Basket.API**
- **Purpose**: Shopping cart management
- **Technology**: ASP.NET Core, gRPC, Redis
- **Database**: Redis (in-memory)
- **Key Features**:
  - Shopping cart operations
  - gRPC service endpoints
  - Session-based cart persistence

#### 4. **Ordering.API**
- **Purpose**: Order management and processing
- **Technology**: ASP.NET Core Web API, Entity Framework Core, MediatR
- **Database**: PostgreSQL
- **Key Features**:
  - Order lifecycle management
  - Domain-driven design patterns
  - CQRS implementation
  - Integration events

#### 5. **Webhooks.API**
- **Purpose**: Webhook management and notifications
- **Technology**: ASP.NET Core Web API
- **Database**: PostgreSQL
- **Key Features**:
  - Webhook registration
  - Event notifications
  - Subscription management

### Supporting Services

#### 6. **OrderProcessor**
- **Purpose**: Background order processing
- **Technology**: .NET Background Service
- **Key Features**:
  - Event-driven order processing
  - Integration with ordering workflow

#### 7. **PaymentProcessor**
- **Purpose**: Payment processing simulation
- **Technology**: .NET Background Service
- **Key Features**:
  - Simulated payment processing
  - Event-driven architecture

### Client Applications

#### 8. **WebApp**
- **Purpose**: Main e-commerce web application
- **Technology**: ASP.NET Core Blazor Server
- **Key Features**:
  - Server-side Blazor components
  - Authentication integration
  - Shopping experience

#### 9. **WebhookClient**
- **Purpose**: Webhook testing and management interface
- **Technology**: ASP.NET Core Blazor Server
- **Key Features**:
  - Webhook testing interface
  - Event monitoring

#### 10. **Mobile BFF (Backend for Frontend)**
- **Purpose**: API gateway for mobile applications
- **Technology**: YARP (Yet Another Reverse Proxy)
- **Key Features**:
  - Request routing
  - Service aggregation
  - Mobile-optimized APIs

## Infrastructure Components

### Data Storage
- **PostgreSQL**: Primary database for most services
- **Redis**: Caching and session storage for Basket service
- **pgvector**: Vector database extension for AI features

### Message Broker
- **RabbitMQ**: Event-driven communication between services
- **Integration Events**: Custom event system for service communication

### Service Discovery & Orchestration
- **.NET Aspire**: Service orchestration and configuration
- **Docker**: Containerization platform
- **Health Checks**: Built-in health monitoring

### Monitoring & Observability
- **OpenTelemetry**: Distributed tracing and metrics
- **Aspire Dashboard**: Centralized monitoring and debugging
- **Structured Logging**: Comprehensive logging throughout services

## Communication Patterns

### Synchronous Communication
- **HTTP/REST APIs**: Primary service-to-service communication
- **gRPC**: High-performance communication (Basket service)
- **OpenAPI/Swagger**: API documentation and testing

### Asynchronous Communication
- **Event Bus**: RabbitMQ-based messaging
- **Integration Events**: Custom event handling system
- **Domain Events**: Internal service event handling

## Security Architecture

### Authentication Flow
1. **Client** → **Identity.API** (OAuth 2.0/OpenID Connect)
2. **Identity.API** → **JWT Token** issuance
3. **Client** → **Services** (Bearer token authentication)

### Authorization
- **Role-based Access Control (RBAC)**
- **Policy-based Authorization**
- **API-level Security**

## Data Architecture

### Database-per-Service Pattern
- **Identity.API**: User data, client configurations
- **Catalog.API**: Product catalog, categories
- **Ordering.API**: Orders, order history
- **Webhooks.API**: Webhook configurations

### Data Consistency
- **Eventual Consistency**: Via integration events
- **Saga Pattern**: For distributed transactions
- **Event Sourcing**: Partial implementation in ordering

## Deployment Architecture

### Containerization
- **Docker Images**: Each service containerized
- **Multi-stage Builds**: Optimized container images
- **Health Checks**: Container health monitoring

### Orchestration
- **.NET Aspire**: Local development and testing
- **Azure Container Apps**: Cloud deployment (via azd)
- **Service Dependencies**: Managed via Aspire configuration

## Technology Stack Summary

### Core Technologies
- **.NET 9**: Latest .NET framework
- **ASP.NET Core**: Web framework
- **Entity Framework Core 9.0.4**: ORM
- **.NET Aspire 9.4.0**: Service orchestration

### Data Technologies
- **PostgreSQL**: Primary database
- **Redis**: Caching and session storage
- **pgvector**: Vector database for AI

### Communication
- **RabbitMQ**: Message broker
- **gRPC**: High-performance RPC
- **YARP**: Reverse proxy

### Authentication
- **Duende IdentityServer 7.1.1**: Identity provider
- **JWT**: Token-based authentication
- **OAuth 2.0/OpenID Connect**: Standard protocols

### Testing
- **MSTest**: Unit testing framework
- **ASP.NET Core Testing**: Integration testing
- **Docker**: Test environment containers

### AI Integration
- **OpenAI**: Text embedding and chat
- **Ollama**: Local AI model support
- **pgvector**: Vector similarity search

## Architectural Patterns

1. **Microservices Architecture**
2. **Domain-Driven Design (DDD)**
3. **Command Query Responsibility Segregation (CQRS)**
4. **Event Sourcing (Partial)**
5. **Saga Pattern**
6. **Backend for Frontend (BFF)**
7. **Database-per-Service**
8. **API Gateway**
9. **Circuit Breaker** (via Polly)
10. **Bulkhead Pattern**

## Quality Attributes

### Scalability
- **Horizontal scaling**: Independent service scaling
- **Load balancing**: Via reverse proxy
- **Caching strategies**: Redis for performance

### Reliability
- **Health checks**: Service monitoring
- **Retry policies**: Resilient communication
- **Circuit breakers**: Fault tolerance

### Security
- **Centralized authentication**: Single identity provider
- **Token-based security**: JWT tokens
- **HTTPS enforcement**: Secure communication

### Maintainability
- **Clean architecture**: Clear separation of concerns
- **Dependency injection**: Loose coupling
- **Configuration management**: External configuration

### Performance
- **Caching**: Redis for frequent data
- **gRPC**: High-performance communication
- **Connection pooling**: Database optimization
- **Async/await**: Non-blocking operations

This architecture provides a solid foundation for a modern, scalable e-commerce platform while demonstrating best practices in .NET microservices development.