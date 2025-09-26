# Developer Guide for eShop

## Quick Start Guide

### Prerequisites
- [.NET 10.0 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) (or .NET 9.0 with global.json modification)
- [Docker Desktop](https://docs.docker.com/get-docker/)
- [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) or [VS Code](https://code.visualstudio.com/)
- Git

### Getting Started (5 minutes)

1. **Clone the Repository**
   ```bash
   git clone https://github.com/gclhub/eShop.git
   cd eShop
   ```

2. **Start the Application**
   ```bash
   # Start all services with Aspire
   dotnet run --project src/eShop.AppHost
   ```

3. **Access the Application**
   - **Aspire Dashboard**: http://localhost:15888 (Service orchestration and monitoring)
   - **Web App**: http://localhost:5000 (Main e-commerce site)
   - **Identity Server**: http://localhost:5001 (Authentication service)

### Understanding the Development Environment

#### .NET Aspire Dashboard
The Aspire dashboard is your command center for development:
- **Services**: View all running services and their health status
- **Logs**: Centralized logging from all services
- **Traces**: Distributed tracing for request flows
- **Metrics**: Real-time performance metrics
- **Environment Variables**: Service configuration

#### Service Architecture Overview
```
eShop.AppHost (Orchestrator)
├── Identity.API        (Port 5001) - Authentication
├── Catalog.API         (Port 5002) - Products
├── Basket.API          (Port 5003) - Shopping Cart
├── Ordering.API        (Port 5004) - Orders
├── Webhooks.API        (Port 5005) - Event Notifications
├── WebApp              (Port 5000) - Main Web Interface
├── WebhookClient       (Port 5006) - Event Consumer
└── Background Services
    ├── OrderProcessor  - Order fulfillment
    └── PaymentProcessor - Payment processing
```

## Service Development Guide

### 1. Identity API Development

**Purpose**: Handles user authentication and authorization using IdentityServer.

**Key Files:**
```
src/Identity.API/
├── Program.cs              # Service configuration
├── Config.cs              # IdentityServer configuration
├── Models/                # User and client models
├── Services/              # Business logic
└── Views/                 # Authentication UI
```

**Common Development Tasks:**

**Adding a new OAuth client:**
```csharp
// In Config.cs
public static IEnumerable<Client> GetClients(IConfiguration configuration)
{
    return new List<Client>
    {
        // Add new client
        new Client
        {
            ClientId = "newclient",
            ClientName = "New Client Application",
            ClientSecrets = { new Secret("secret".Sha256()) },
            AllowedGrantTypes = GrantTypes.AuthorizationCode,
            RedirectUris = { "https://localhost:7000/signin-oidc" },
            PostLogoutRedirectUris = { "https://localhost:7000/signout-callback-oidc" },
            AllowedScopes = { "openid", "profile", "orders", "basket" }
        }
    };
}
```

**Testing Authentication:**
```bash
# Get access token
curl -X POST http://localhost:5001/connect/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials&client_id=webapp&client_secret=secret&scope=catalog"
```

### 2. Catalog API Development

**Purpose**: Manages product catalog, including AI-powered search capabilities.

**Key Features:**
- Product CRUD operations
- Category and brand management
- Vector search with pgvector
- Image management

**Adding a new product endpoint:**
```csharp
// In Catalog.API/Apis/CatalogApi.cs
public static RouteGroupBuilder MapCatalogApiV1(this IEndpointRouteBuilder routes)
{
    var api = routes.MapGroup("/api/catalog").HasApiVersion(1.0);
    
    // Add new endpoint
    api.MapGet("/featured", async (CatalogContext context) =>
    {
        var featured = await context.CatalogItems
            .Where(x => x.AvailableStock > 0)
            .OrderByDescending(x => x.Id) // Replace with featured logic
            .Take(10)
            .ToListAsync();
            
        return Results.Ok(featured);
    })
    .WithName("GetFeaturedProducts")
    .Produces<CatalogItem[]>();
    
    return api;
}
```

**Database Migrations:**
```bash
# Create migration
cd src/Catalog.API
dotnet ef migrations add AddFeaturedFlag

# Apply migration (handled automatically by Aspire)
# Migrations are applied on startup via builder.Services.AddMigration<CatalogContext>();
```

### 3. Basket API Development

**Purpose**: High-performance shopping cart management using gRPC and Redis.

**Key Files:**
```
src/Basket.API/
├── Program.cs              # Service configuration
├── Grpc/                   # gRPC service implementations
├── Model/                  # Basket domain models
├── Repositories/           # Redis data access
└── Proto/                  # gRPC protocol definitions
```

**Adding new basket operations:**
```csharp
// In Grpc/BasketService.cs
public override async Task<CustomerBasketResponse> GetBasket(GetBasketRequest request, ServerCallContext context)
{
    var userId = context.GetUserIdentity();
    var basket = await _repository.GetBasketAsync(userId);
    
    return new CustomerBasketResponse
    {
        BuyerId = basket.BuyerId,
        Items = { basket.Items.Select(MapToBasketItem) }
    };
}

private static BasketItem MapToBasketItem(Model.BasketItem item) => new()
{
    ProductId = item.ProductId,
    ProductName = item.ProductName,
    UnitPrice = (double)item.UnitPrice,
    Quantity = item.Quantity,
    PictureUrl = item.PictureUrl
};
```

**Testing gRPC Services:**
```bash
# Install grpcurl
go install github.com/fullstorydev/grpcurl/cmd/grpcurl@latest

# Test basket service
grpcurl -plaintext localhost:5003 list
grpcurl -plaintext -d '{"user_id": "test-user"}' localhost:5003 Basket/GetBasket
```

### 4. Ordering API Development

**Purpose**: Complex order management with Domain-Driven Design patterns.

**Key Concepts:**
- **Aggregates**: Order, Buyer (business entities with consistency boundaries)
- **Domain Events**: OrderStarted, OrderStatusChanged, etc.
- **Integration Events**: Cross-service communication
- **Value Objects**: Address, Money, OrderItem

**Adding new order status:**
```csharp
// In Ordering.Domain/AggregatesModel/OrderAggregate/OrderStatus.cs
public static class OrderStatus
{
    public static OrderStatus Submitted = new(1, nameof(Submitted).ToLowerInvariant());
    public static OrderStatus AwaitingValidation = new(2, nameof(AwaitingValidation).ToLowerInvariant());
    public static OrderStatus StockConfirmed = new(3, nameof(StockConfirmed).ToLowerInvariant());
    public static OrderStatus Paid = new(4, nameof(Paid).ToLowerInvariant());
    public static OrderStatus Shipped = new(5, nameof(Shipped).ToLowerInvariant());
    public static OrderStatus Cancelled = new(6, nameof(Cancelled).ToLowerInvariant());
    // Add new status
    public static OrderStatus Delivered = new(7, nameof(Delivered).ToLowerInvariant());
}

// In Order aggregate
public void SetDeliveredStatus()
{
    if (_orderStatus != OrderStatus.Shipped)
    {
        StatusChangeException(OrderStatus.Delivered);
    }

    _orderStatus = OrderStatus.Delivered;
    AddDomainEvent(new OrderStatusChangedToDeliveredDomainEvent(Id, OrderItems));
}
```

### 5. WebApp (Blazor) Development

**Purpose**: Server-side Blazor application providing the main e-commerce interface.

**Key Components:**
```
src/WebApp/Components/
├── Pages/                  # Blazor pages
├── Layout/                 # Layout components
└── Chatbot/               # AI chatbot components
```

**Creating a new page:**
```razor
@* Pages/ProductDetails.razor *@
@page "/products/{productId:int}"
@using eShop.WebApp.Services
@inject CatalogService CatalogService
@inject BasketService BasketService

<PageTitle>@product?.Name - eShop</PageTitle>

<div class="product-details">
    @if (product != null)
    {
        <div class="product-info">
            <h1>@product.Name</h1>
            <p class="price">$@product.Price</p>
            <p class="description">@product.Description</p>
            
            <button class="btn btn-primary" @onclick="AddToBasket">
                Add to Cart
            </button>
        </div>
        
        <div class="product-image">
            <img src="/product-images/@product.Id" alt="@product.Name" />
        </div>
    }
</div>

@code {
    [Parameter] public int ProductId { get; set; }
    private CatalogItem? product;

    protected override async Task OnInitializedAsync()
    {
        product = await CatalogService.GetCatalogItem(ProductId);
    }

    private async Task AddToBasket()
    {
        if (product != null)
        {
            await BasketService.AddItemToBasketAsync(product.Id, 1);
        }
    }
}
```

## Event-Driven Development

### Publishing Integration Events

```csharp
// In a service (e.g., Ordering.API)
public class OrderService
{
    private readonly IEventBus _eventBus;

    public async Task CreateOrderAsync(CreateOrderCommand command)
    {
        // Business logic
        var order = new Order(command.BuyerId, command.Items);
        await _repository.SaveAsync(order);

        // Publish integration event
        var integrationEvent = new OrderStartedIntegrationEvent(
            order.Id, 
            order.BuyerId, 
            order.Items.Select(i => new OrderItemDto(i.ProductId, i.Quantity)));
            
        await _eventBus.PublishAsync(integrationEvent);
    }
}
```

### Handling Integration Events

```csharp
// In another service (e.g., Basket.API)
public class OrderStartedIntegrationEventHandler : IIntegrationEventHandler<OrderStartedIntegrationEvent>
{
    private readonly IBasketRepository _repository;

    public async Task Handle(OrderStartedIntegrationEvent @event)
    {
        // Clear user's basket after order is started
        await _repository.DeleteBasketAsync(@event.BuyerId);
    }
}

// Register handler in Program.cs
builder.AddRabbitMqEventBus("EventBus")
       .AddEventBusSubscriptions()
       .AddSubscription<OrderStartedIntegrationEvent, OrderStartedIntegrationEventHandler>();
```

## Database Development

### Entity Framework Patterns

**DbContext Configuration:**
```csharp
public class CatalogContext : DbContext
{
    public DbSet<CatalogItem> CatalogItems { get; set; }
    public DbSet<CatalogBrand> CatalogBrands { get; set; }
    public DbSet<CatalogType> CatalogTypes { get; set; }

    protected override void OnModelCreating(ModelBuilder builder)
    {
        builder.Entity<CatalogItem>(entity =>
        {
            entity.Property(e => e.Name)
                  .IsRequired()
                  .HasMaxLength(50);
                  
            entity.Property(e => e.Price)
                  .HasColumnType("decimal(18,2)");
                  
            // Vector search support
            entity.Property(e => e.Embedding)
                  .HasColumnType("vector");
        });
    }
}
```

**Repository Pattern:**
```csharp
public class CatalogRepository : ICatalogRepository
{
    private readonly CatalogContext _context;

    public async Task<CatalogItem> GetByIdAsync(int id)
    {
        return await _context.CatalogItems
            .Include(x => x.CatalogBrand)
            .Include(x => x.CatalogType)
            .FirstOrDefaultAsync(x => x.Id == id);
    }

    public async Task<PaginatedItems<CatalogItem>> GetItemsAsync(int pageIndex, int pageSize)
    {
        var totalItems = await _context.CatalogItems.LongCountAsync();
        
        var items = await _context.CatalogItems
            .OrderBy(c => c.Name)
            .Skip(pageSize * pageIndex)
            .Take(pageSize)
            .ToListAsync();

        return new PaginatedItems<CatalogItem>(pageIndex, pageSize, totalItems, items);
    }
}
```

## Testing Guide

### Unit Testing

```csharp
public class BasketServiceTests
{
    private readonly Mock<IBasketRepository> _mockRepository;
    private readonly BasketService _basketService;

    public BasketServiceTests()
    {
        _mockRepository = new Mock<IBasketRepository>();
        _basketService = new BasketService(_mockRepository.Object);
    }

    [Fact]
    public async Task GetBasket_ReturnsEmptyBasket_WhenBasketDoesNotExist()
    {
        // Arrange
        var buyerId = "test-buyer";
        _mockRepository.Setup(x => x.GetBasketAsync(buyerId))
                      .ReturnsAsync((CustomerBasket)null);

        // Act
        var result = await _basketService.GetBasketAsync(buyerId);

        // Assert
        result.Should().NotBeNull();
        result.BuyerId.Should().Be(buyerId);
        result.Items.Should().BeEmpty();
    }
}
```

### Integration Testing with WebApplicationFactory

```csharp
public class CatalogApiTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;
    private readonly WebApplicationFactory<Program> _factory;

    public CatalogApiTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Use in-memory database for testing
                services.AddDbContext<CatalogContext>(options =>
                    options.UseInMemoryDatabase("TestDb"));
            });
        });
        
        _client = _factory.CreateClient();
    }

    [Fact]
    public async Task GetCatalogItems_ReturnsSuccessStatusCode()
    {
        var response = await _client.GetAsync("/api/catalog/items");
        response.EnsureSuccessStatusCode();
    }
}
```

## Debugging Guide

### Debugging with Aspire

1. **Set Breakpoints**: Set breakpoints in any service
2. **Start Debugging**: F5 in Visual Studio or `dotnet run` with debugger attached
3. **View Logs**: Use Aspire dashboard for centralized logging
4. **Trace Requests**: Follow distributed traces across services

### Common Debugging Scenarios

**Authentication Issues:**
```bash
# Check JWT token
curl -H "Authorization: Bearer YOUR_TOKEN" http://localhost:5002/api/catalog/items
```

**Database Issues:**
```bash
# Connect to PostgreSQL
docker exec -it postgres-container psql -U postgres -d catalogdb
```

**Redis Issues:**
```bash
# Connect to Redis
docker exec -it redis-container redis-cli
```

## Performance Optimization

### Monitoring Performance

```csharp
// Add custom metrics
public class CatalogMetrics
{
    private readonly Counter<int> _catalogRequests;
    private readonly Histogram<double> _catalogResponseTime;

    public void RecordRequest(double responseTime)
    {
        _catalogRequests.Add(1);
        _catalogResponseTime.Record(responseTime);
    }
}
```

### Caching Best Practices

```csharp
// Use memory cache for frequently accessed data
public class CachedCatalogService
{
    private readonly IMemoryCache _cache;
    private readonly ICatalogService _catalogService;

    public async Task<CatalogItem[]> GetFeaturedItemsAsync()
    {
        return await _cache.GetOrCreateAsync("featured_items", async entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);
            return await _catalogService.GetFeaturedItemsAsync();
        });
    }
}
```

This developer guide provides everything needed to start contributing to the eShop project effectively.