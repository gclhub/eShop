# Service Interactions and Data Flow

## Service Communication Matrix

### Synchronous Interactions (Request/Response)

| From Service | To Service | Protocol | Purpose | Authentication |
|-------------|------------|----------|---------|----------------|
| WebApp | Identity API | HTTP/REST | User authentication, token validation | Cookie-based |
| WebApp | Catalog API | HTTP/REST | Product listing, search, details | JWT Bearer |
| WebApp | Basket API | gRPC | Cart operations (add, update, remove) | JWT Bearer |
| WebApp | Ordering API | HTTP/REST | Order placement, order history | JWT Bearer |
| Mobile BFF | Identity API | HTTP/REST | Mobile authentication | JWT Bearer |
| Mobile BFF | Catalog API | HTTP/REST | Product data for mobile | JWT Bearer |
| Mobile BFF | Ordering API | HTTP/REST | Order management for mobile | JWT Bearer |
| ClientApp (MAUI) | Mobile BFF | HTTP/REST | All mobile operations | JWT Bearer |
| WebhookClient | Webhooks API | HTTP/REST | Webhook subscription management | JWT Bearer |
| Order Processor | Ordering API | HTTP/REST | Order status updates | Service-to-service |
| Payment Processor | Ordering API | HTTP/REST | Payment confirmation | Service-to-service |

### Asynchronous Interactions (Event-Driven)

| Publisher | Event Type | Subscribers | Message Bus | Purpose |
|-----------|------------|-------------|-------------|---------|
| Ordering API | OrderStartedIntegrationEvent | Basket API | RabbitMQ | Clear user's basket after order |
| Ordering API | OrderStatusChangedIntegrationEvent | WebApp, Webhooks API | RabbitMQ | Notify order status updates |
| Catalog API | ProductPriceChangedIntegrationEvent | Basket API | RabbitMQ | Update basket item prices |
| Payment Processor | PaymentSucceededIntegrationEvent | Order Processor | RabbitMQ | Trigger order fulfillment |
| Payment Processor | PaymentFailedIntegrationEvent | Ordering API | RabbitMQ | Mark order as payment failed |

## Detailed Service Flows

### 1. User Registration and Authentication Flow
```mermaid
sequenceDiagram
    participant U as User
    participant W as WebApp
    participant I as Identity API
    participant DB as PostgreSQL

    U->>W: Access application
    W->>I: Redirect to authentication
    I->>U: Display login/register form
    U->>I: Submit credentials
    I->>DB: Validate/create user
    DB->>I: User data
    I->>I: Generate JWT tokens
    I->>W: Redirect with authorization code
    W->>I: Exchange code for tokens
    I->>W: Return access & refresh tokens
    W->>U: Authenticated application access
```

### 2. Product Browsing and Search Flow
```mermaid
sequenceDiagram
    participant U as User
    participant W as WebApp
    participant C as Catalog API
    participant DB as PostgreSQL
    participant AI as OpenAI/Ollama

    U->>W: Browse products or search
    W->>C: GET /api/catalog/items?search=...
    C->>AI: Generate embedding (if AI search)
    AI->>C: Vector embedding
    C->>DB: Query products (with vector search if applicable)
    DB->>C: Product results
    C->>W: Product list with pagination
    W->>U: Display products
```

### 3. Shopping Cart Management Flow
```mermaid
sequenceDiagram
    participant U as User
    participant W as WebApp
    participant B as Basket API
    participant R as Redis
    participant C as Catalog API

    U->>W: Add item to cart
    W->>C: Validate product exists
    C->>W: Product details
    W->>B: AddItemToBasket (gRPC)
    B->>R: Store/update basket
    R->>B: Confirmation
    B->>W: Updated basket
    W->>U: Cart updated confirmation
```

### 4. Order Placement Flow
```mermaid
sequenceDiagram
    participant U as User
    participant W as WebApp
    participant O as Ordering API
    participant B as Basket API
    participant E as Event Bus
    participant P as Payment Processor
    participant DB as PostgreSQL

    U->>W: Checkout/place order
    W->>B: Get user's basket
    B->>W: Basket items
    W->>O: POST /api/orders (create order)
    O->>DB: Store order
    O->>E: Publish OrderStartedIntegrationEvent
    E->>B: Clear user's basket
    E->>P: Process payment
    P->>E: Payment result event
    E->>O: Update order status
    O->>DB: Update order
    O->>E: Publish OrderStatusChangedIntegrationEvent
    E->>W: Notify user of order status
    W->>U: Order confirmation
```

### 5. Event Processing Flow
```mermaid
sequenceDiagram
    participant O as Ordering API
    participant E as Event Bus
    participant WH as Webhooks API
    participant WC as WebhookClient
    participant ES as External System

    O->>E: Publish OrderStatusChanged event
    E->>WH: Event notification
    WH->>WC: HTTP webhook call
    WC->>ES: Forward event to external system
    ES->>WC: Acknowledgment
    WC->>WH: Confirm delivery
```

## Data Flow Patterns

### 1. Read-Heavy Operations (Catalog Browsing)
- **Pattern**: Cache-aside with Redis
- **Flow**: Client → WebApp → Catalog API → Cache Check → Database (if cache miss)
- **Optimization**: Vector search with pgvector for AI-powered product recommendations

### 2. Write-Heavy Operations (Order Processing)
- **Pattern**: Event sourcing with eventual consistency
- **Flow**: Command → Domain Model → Events → Event Handlers → Database Updates
- **Consistency**: Strong consistency within service boundaries, eventual consistency across services

### 3. Real-time Updates (Order Status)
- **Pattern**: Event-driven notifications
- **Flow**: Domain Event → Integration Event → Message Bus → Subscribers → Client Notification
- **Technology**: SignalR for real-time web updates, push notifications for mobile

## Security Data Flow

### 1. Authentication Flow (OAuth2/OpenID Connect)
```
User → WebApp → Identity API (Authorization Server)
     ← Authorization Code ←
WebApp → Identity API (Token Endpoint)
     ← Access Token + ID Token ←
```

### 2. API Authorization Flow
```
Client → API Gateway → Service
       ← JWT Token ←
Service → Identity API (Token Validation)
        ← Token Claims ←
Service → Business Logic → Response
```

### 3. Service-to-Service Communication
```
Service A → Service B (with JWT)
Service B → Validate Token Locally (or with Identity API)
Service B → Process Request → Response
```

## Performance and Scalability Patterns

### 1. Caching Strategy
- **L1 Cache**: In-memory caching within each service
- **L2 Cache**: Redis for cross-service caching
- **L3 Cache**: CDN for static assets and product images
- **Cache Invalidation**: Event-driven cache invalidation

### 2. Database Access Patterns
- **Read Replicas**: For read-heavy operations (catalog browsing)
- **Connection Pooling**: Optimized database connections
- **Query Optimization**: Indexes on frequently queried fields
- **Pagination**: Cursor-based pagination for large datasets

### 3. Asynchronous Processing
- **Background Services**: Order and payment processing
- **Message Queues**: RabbitMQ for reliable message delivery
- **Retry Policies**: Exponential backoff for failed operations
- **Dead Letter Queues**: For failed message processing

## Error Handling and Resilience

### 1. Circuit Breaker Pattern
- **Implementation**: Polly policies in HTTP clients
- **Trigger**: Multiple consecutive failures
- **Fallback**: Cached responses or graceful degradation

### 2. Retry Policies
- **Transient Failures**: Network timeouts, temporary service unavailability
- **Exponential Backoff**: Increasing delay between retries
- **Maximum Attempts**: Prevent infinite retry loops

### 3. Bulkhead Pattern
- **Resource Isolation**: Separate thread pools for different operations
- **Failure Isolation**: Prevent cascading failures
- **Monitoring**: Health checks and circuit breaker metrics

This service interaction model ensures reliable, scalable, and maintainable communication between all components of the eShop application.