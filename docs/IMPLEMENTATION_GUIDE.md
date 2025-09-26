# eShop Implementation Guide

## Getting Started for New Developers

This guide provides comprehensive information for developers joining the eShop project, including setup instructions, development workflows, and architectural patterns.

## Development Environment Setup

### Prerequisites

1. **.NET 9 SDK** - Latest version with preview features enabled
2. **Docker Desktop** - For containerized services (PostgreSQL, Redis, RabbitMQ)
3. **Visual Studio 2022 v17.10+** or **Visual Studio Code** with C# Dev Kit
4. **Git** - Version control
5. **Azure CLI** (optional) - For cloud deployment

### Initial Setup

```bash
# Clone the repository
git clone https://github.com/gclhub/eShop.git
cd eShop

# Install required .NET workloads
dotnet workload restore

# Restore NuGet packages
dotnet restore eShop.Web.slnf

# Ensure Docker Desktop is running
docker --version

# Start the application with Aspire
dotnet run --project src/eShop.AppHost/eShop.AppHost.csproj
```

### Development Workflow

#### 1. Running the Application Locally

```bash
# Method 1: Using .NET Aspire (Recommended)
dotnet run --project src/eShop.AppHost/eShop.AppHost.csproj

# Method 2: Using Visual Studio
# Open eShop.Web.slnf in Visual Studio
# Set eShop.AppHost as startup project
# Press F5 or Ctrl+F5
```

#### 2. Accessing Services

Once running, access these URLs:
- **Aspire Dashboard**: `http://localhost:19000` (or check console output for login URL)
- **Web Application**: `http://localhost:5000` or `https://localhost:5001`
- **Identity Server**: `http://localhost:5002` or `https://localhost:5003`
- **Catalog API**: `http://localhost:5004` (Swagger: `/swagger`)
- **Ordering API**: `http://localhost:5005` (Swagger: `/swagger`)

#### 3. Database Management

```bash
# The application automatically applies migrations on startup
# To manually manage migrations:

# Add migration (example for Catalog)
cd src/Catalog.API
dotnet ef migrations add InitialCreate --context CatalogContext

# Update database
dotnet ef database update --context CatalogContext

# Generate SQL scripts
dotnet ef migrations script --context CatalogContext
```

## Project Structure Guide

### Solution Organization

```
eShop/
├── src/                          # Source code
│   ├── eShop.AppHost/           # Aspire orchestration host
│   ├── eShop.ServiceDefaults/   # Shared service configurations
│   ├── Identity.API/            # Authentication service
│   ├── Catalog.API/             # Product catalog service
│   ├── Basket.API/              # Shopping cart service
│   ├── Ordering.API/            # Order management service
│   ├── Webhooks.API/            # Webhook management service
│   ├── OrderProcessor/          # Background order processing
│   ├── PaymentProcessor/        # Background payment processing
│   ├── WebApp/                  # Main web application
│   ├── WebhookClient/           # Webhook testing client
│   ├── WebAppComponents/        # Shared Blazor components
│   ├── EventBus/                # Event bus abstractions
│   ├── EventBusRabbitMQ/        # RabbitMQ implementation
│   ├── IntegrationEventLogEF/   # Event logging infrastructure
│   ├── Ordering.Domain/         # Domain models
│   ├── Ordering.Infrastructure/ # Data access layer
│   └── Shared/                  # Shared utilities
├── tests/                       # Test projects
├── docs/                        # Documentation
└── img/                         # Images and diagrams
```

### Service Architecture Patterns

#### 1. API Service Structure (e.g., Catalog.API)

```
Catalog.API/
├── Apis/                        # API endpoint definitions
│   └── CatalogApi.cs           # Minimal API endpoints
├── Extensions/                  # Service extensions
│   └── Extensions.cs           # DI container configuration
├── Infrastructure/              # Data access
│   ├── CatalogContext.cs       # EF Core context
│   └── EntityConfigurations/   # Entity mappings
├── IntegrationEvents/          # Event handlers
├── Model/                      # Domain models
├── Services/                   # Business logic services
├── Program.cs                  # Application entry point
└── appsettings.json           # Configuration
```

#### 2. Domain-Driven Design Structure (Ordering)

```
Ordering.Domain/
├── AggregateModel/             # Domain aggregates
│   ├── OrderAggregate/        # Order aggregate root
│   └── BuyerAggregate/        # Buyer aggregate root
├── Events/                     # Domain events
├── Exceptions/                 # Domain exceptions
└── SeedWork/                  # Base classes and interfaces

Ordering.Infrastructure/
├── EntityConfigurations/       # EF Core configurations
├── Repositories/               # Repository implementations
├── MediatorExtensions/         # MediatR extensions
└── OrderingContext.cs         # EF Core context
```

## Development Patterns and Best Practices

### 1. API Development

#### Minimal APIs Pattern

```csharp
// Example: Catalog API endpoints
public static class CatalogApi
{
    public static RouteGroupBuilder MapCatalogApi(this IEndpointRouteBuilder app)
    {
        var api = app.MapGroup("api/catalog")
            .HasApiVersion(1.0)
            .WithTags("Catalog")
            .RequireAuthorization();

        // GET /api/catalog/items
        api.MapGet("items", GetCatalogItems)
           .WithName("GetCatalogItems")
           .WithSummary("Get catalog items with pagination")
           .Produces<PaginatedItems<CatalogItem>>();

        // GET /api/catalog/items/{id}
        api.MapGet("items/{id:int}", GetCatalogItem)
           .WithName("GetCatalogItem")
           .WithSummary("Get catalog item by ID")
           .Produces<CatalogItem>()
           .Produces(404);

        return api;
    }

    private static async Task<Results<Ok<PaginatedItems<CatalogItem>>, BadRequest<string>>> 
        GetCatalogItems(
            [AsParameters] CatalogItemsRequest request,
            [FromServices] ICatalogService catalogService)
    {
        try
        {
            var items = await catalogService.GetCatalogItemsAsync(
                request.PageIndex, request.PageSize);
            return TypedResults.Ok(items);
        }
        catch (Exception ex)
        {
            return TypedResults.BadRequest(ex.Message);
        }
    }
}
```

#### Service Registration Pattern

```csharp
// Extensions/Extensions.cs
public static class Extensions
{
    public static void AddApplicationServices(this IHostApplicationBuilder builder)
    {
        // Database
        builder.AddNpgsqlDbContext<CatalogContext>("catalogdb");

        // Services
        builder.Services.AddScoped<ICatalogService, CatalogService>();
        builder.Services.AddScoped<ICatalogIntegrationEventService, CatalogIntegrationEventService>();

        // Event bus
        builder.AddRabbitMqEventBus("EventBus")
               .AddSubscription<OrderStatusChangedToAwaitingValidationIntegrationEvent, 
                               OrderStatusChangedToAwaitingValidationIntegrationEventHandler>();

        // Health checks
        builder.Services.AddHealthChecks()
               .AddNpgsql(builder.Configuration.GetConnectionString("catalogdb"));
    }
}
```

### 2. Event-Driven Architecture

#### Integration Event Pattern

```csharp
// Define integration event
public record ProductPriceChangedIntegrationEvent(
    int ProductId, 
    decimal NewPrice, 
    decimal OldPrice) : IntegrationEvent;

// Event handler
public class ProductPriceChangedIntegrationEventHandler 
    : IIntegrationEventHandler<ProductPriceChangedIntegrationEvent>
{
    private readonly IBasketRepository _basketRepository;
    private readonly ILogger<ProductPriceChangedIntegrationEventHandler> _logger;

    public async Task Handle(ProductPriceChangedIntegrationEvent @event)
    {
        _logger.LogInformation("Handling price change for product {ProductId}: {OldPrice} -> {NewPrice}",
            @event.ProductId, @event.OldPrice, @event.NewPrice);

        var userBaskets = await _basketRepository.GetBasketsWithProduct(@event.ProductId);
        
        foreach (var basket in userBaskets)
        {
            await UpdateBasketWithNewPrice(basket, @event.ProductId, @event.NewPrice);
        }
    }
}

// Publishing events
public class CatalogService
{
    private readonly ICatalogIntegrationEventService _eventService;

    public async Task UpdateProductPriceAsync(int productId, decimal newPrice)
    {
        var product = await _repository.GetProductAsync(productId);
        var oldPrice = product.Price;
        
        product.UpdatePrice(newPrice);
        await _repository.UpdateAsync(product);

        // Publish integration event
        var @event = new ProductPriceChangedIntegrationEvent(productId, newPrice, oldPrice);
        await _eventService.PublishEventAsync(@event);
    }
}
```

### 3. Domain-Driven Design Patterns

#### Aggregate Root Pattern

```csharp
// Order aggregate root
public class Order : Entity, IAggregateRoot
{
    private readonly List<OrderItem> _orderItems = new();
    private readonly List<IDomainEvent> _domainEvents = new();

    public OrderId Id { get; private set; }
    public OrderStatus OrderStatus { get; private set; }
    public CustomerId CustomerId { get; private set; }
    public IReadOnlyCollection<OrderItem> OrderItems => _orderItems.AsReadOnly();

    public static Order Create(CustomerId customerId, Address address, PaymentMethod payment)
    {
        var order = new Order
        {
            Id = OrderId.New(),
            CustomerId = customerId,
            OrderStatus = OrderStatus.Submitted
        };

        // Add domain event
        order.AddDomainEvent(new OrderStartedDomainEvent(order, customerId));
        return order;
    }

    public void AddOrderItem(ProductId productId, string productName, decimal unitPrice, int units)
    {
        var existingItem = _orderItems.FirstOrDefault(i => i.ProductId == productId);
        
        if (existingItem != null)
        {
            existingItem.AddUnits(units);
        }
        else
        {
            var orderItem = new OrderItem(productId, productName, unitPrice, units);
            _orderItems.Add(orderItem);
        }
    }

    public void SetAwaitingValidationStatus()
    {
        if (OrderStatus != OrderStatus.Submitted)
        {
            StatusChangeException(OrderStatus.AwaitingValidation);
        }

        OrderStatus = OrderStatus.AwaitingValidation;
        AddDomainEvent(new OrderStatusChangedToAwaitingValidationDomainEvent(Id, OrderItems));
    }

    private void AddDomainEvent(IDomainEvent eventItem)
    {
        _domainEvents.Add(eventItem);
    }

    public IReadOnlyCollection<IDomainEvent> DomainEvents => _domainEvents.AsReadOnly();
    public void ClearDomainEvents() => _domainEvents.Clear();
}
```

#### Repository Pattern

```csharp
// Repository interface
public interface IOrderRepository : IRepository<Order>
{
    Task<Order> GetAsync(int orderId);
    Task<Order> AddAsync(Order order);
    Task UpdateAsync(Order order);
    Task<IEnumerable<Order>> GetOrdersByCustomerAsync(string customerId);
}

// Repository implementation
public class OrderRepository : IOrderRepository
{
    private readonly OrderingContext _context;

    public IUnitOfWork UnitOfWork => _context;

    public async Task<Order> GetAsync(int orderId)
    {
        var order = await _context.Orders
            .Include(o => o.OrderItems)
            .FirstOrDefaultAsync(o => o.Id == orderId);

        return order ?? throw new OrderNotFoundException($"Order with id {orderId} not found");
    }

    public async Task<Order> AddAsync(Order order)
    {
        return _context.Orders.Add(order).Entity;
    }
}
```

### 4. Authentication and Authorization

#### JWT Configuration

```csharp
// Identity Server configuration
public static class Config
{
    public static IEnumerable<Client> GetClients(IConfiguration configuration)
    {
        return new[]
        {
            new Client
            {
                ClientId = "webapp",
                ClientSecrets = { new Secret("secret".Sha256()) },
                AllowedGrantTypes = GrantTypes.Code,
                RedirectUris = { $"{configuration["WebAppClient"]}/signin-oidc" },
                PostLogoutRedirectUris = { $"{configuration["WebAppClient"]}/signout-callback-oidc" },
                AllowOfflineAccess = true,
                AllowedScopes = { "openid", "profile", "orders", "basket", "webhooks" }
            }
        };
    }

    public static IEnumerable<ApiScope> GetApiScopes()
    {
        return new[]
        {
            new ApiScope("orders", "Ordering API"),
            new ApiScope("basket", "Basket API"),
            new ApiScope("catalog", "Catalog API"),
            new ApiScope("webhooks", "Webhooks API")
        };
    }
}
```

#### API Authorization

```csharp
// JWT Bearer authentication in API
public static void AddApplicationServices(this IHostApplicationBuilder builder)
{
    var identityUrl = builder.Configuration.GetRequiredValue("Identity__Url");
    
    builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
        .AddJwtBearer(options =>
        {
            options.Authority = identityUrl;
            options.RequireHttpsMetadata = false;
            options.Audience = "orders";
            options.TokenValidationParameters = new TokenValidationParameters
            {
                ValidateAudience = false
            };
        });

    builder.Services.AddAuthorization(options =>
    {
        options.AddPolicy("ApiScope", policy =>
        {
            policy.RequireAuthenticatedUser();
            policy.RequireClaim("scope", "orders");
        });
    });
}
```

## Testing Strategy

### 1. Unit Testing

```csharp
[TestClass]
public class OrderTests
{
    [TestMethod]
    public void CreateOrder_WithValidData_ShouldCreateOrder()
    {
        // Arrange
        var customerId = new CustomerId(Guid.NewGuid());
        var address = new Address("123 Main St", "Anytown", "12345", "US");
        var payment = new PaymentMethod("Credit Card", "1234-5678-9012-3456");

        // Act
        var order = Order.Create(customerId, address, payment);

        // Assert
        Assert.IsNotNull(order);
        Assert.AreEqual(OrderStatus.Submitted, order.OrderStatus);
        Assert.AreEqual(customerId, order.CustomerId);
        Assert.IsTrue(order.DomainEvents.Any(e => e is OrderStartedDomainEvent));
    }

    [TestMethod]
    public void AddOrderItem_WithNewProduct_ShouldAddItem()
    {
        // Arrange
        var order = CreateValidOrder();
        var productId = new ProductId(1);
        var productName = "Test Product";
        var unitPrice = 10.00m;
        var units = 2;

        // Act
        order.AddOrderItem(productId, productName, unitPrice, units);

        // Assert
        Assert.AreEqual(1, order.OrderItems.Count);
        var item = order.OrderItems.First();
        Assert.AreEqual(productId, item.ProductId);
        Assert.AreEqual(units, item.Units);
    }
}
```

### 2. Integration Testing

```csharp
[TestClass]
public class CatalogApiTests : IClassFixture<CatalogApiFactory>
{
    private readonly CatalogApiFactory _factory;
    private readonly HttpClient _client;

    public CatalogApiTests(CatalogApiFactory factory)
    {
        _factory = factory;
        _client = factory.CreateClient();
    }

    [TestMethod]
    public async Task GetCatalogItems_ShouldReturnItems()
    {
        // Act
        var response = await _client.GetAsync("/api/catalog/items");

        // Assert
        response.EnsureSuccessStatusCode();
        var content = await response.Content.ReadAsStringAsync();
        var items = JsonSerializer.Deserialize<PaginatedItems<CatalogItem>>(content);
        
        Assert.IsNotNull(items);
        Assert.IsTrue(items.Data.Any());
    }
}

// Test factory
public class CatalogApiFactory : WebApplicationFactory<Program>
{
    protected override IHost CreateHost(IHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // Replace database with in-memory version
            services.RemoveAll(typeof(DbContextOptions<CatalogContext>));
            services.AddDbContext<CatalogContext>(options =>
            {
                options.UseInMemoryDatabase("TestDb");
            });
        });

        return base.CreateHost(builder);
    }
}
```

### 3. Functional Testing

```csharp
[TestClass]
public class OrderingFunctionalTests
{
    [TestMethod]
    public async Task CompleteOrderWorkflow_ShouldProcessSuccessfully()
    {
        // Arrange
        using var appHost = await DistributedApplicationTestingBuilder
            .CreateAsync<Projects.eShop_AppHost>();
        
        await using var app = await appHost.BuildAsync();
        await app.StartAsync();

        var httpClient = app.CreateHttpClient("webapp");

        // Act & Assert
        // 1. Login
        var loginResponse = await httpClient.PostAsync("/Account/Login", 
            new FormUrlEncodedContent(new[]
            {
                new KeyValuePair<string, string>("Email", "test@example.com"),
                new KeyValuePair<string, string>("Password", "Pass@word1")
            }));

        loginResponse.EnsureSuccessStatusCode();

        // 2. Add items to basket
        var addToBasketResponse = await httpClient.PostAsync("/Basket/AddItem",
            new FormUrlEncodedContent(new[]
            {
                new KeyValuePair<string, string>("ProductId", "1"),
                new KeyValuePair<string, string>("Quantity", "2")
            }));

        addToBasketResponse.EnsureSuccessStatusCode();

        // 3. Checkout
        var checkoutResponse = await httpClient.PostAsync("/Checkout", new StringContent(""));
        checkoutResponse.EnsureSuccessStatusCode();
    }
}
```

## Performance Optimization Guidelines

### 1. Database Optimization

```csharp
// Use projections for queries
public async Task<IEnumerable<CatalogItemDto>> GetCatalogItemsAsync(int pageIndex, int pageSize)
{
    return await _context.CatalogItems
        .AsNoTracking()  // Read-only query
        .Select(item => new CatalogItemDto  // Projection
        {
            Id = item.Id,
            Name = item.Name,
            Price = item.Price,
            PictureUri = item.PictureUri
        })
        .Skip(pageIndex * pageSize)
        .Take(pageSize)
        .ToListAsync();
}

// Use split queries for complex includes
public async Task<Order> GetOrderWithItemsAsync(int orderId)
{
    return await _context.Orders
        .AsSplitQuery()  // Separate queries for includes
        .Include(o => o.OrderItems)
        .Include(o => o.Address)
        .FirstOrDefaultAsync(o => o.Id == orderId);
}
```

### 2. Caching Strategies

```csharp
// Distributed caching
public class CachedCatalogService : ICatalogService
{
    private readonly ICatalogService _catalogService;
    private readonly IDistributedCache _cache;
    private readonly ILogger<CachedCatalogService> _logger;

    public async Task<CatalogItem> GetCatalogItemAsync(int id)
    {
        var cacheKey = $"catalog_item_{id}";
        var cachedItem = await _cache.GetStringAsync(cacheKey);

        if (cachedItem != null)
        {
            _logger.LogDebug("Cache hit for catalog item {Id}", id);
            return JsonSerializer.Deserialize<CatalogItem>(cachedItem);
        }

        _logger.LogDebug("Cache miss for catalog item {Id}", id);
        var item = await _catalogService.GetCatalogItemAsync(id);

        if (item != null)
        {
            await _cache.SetStringAsync(
                cacheKey,
                JsonSerializer.Serialize(item),
                new DistributedCacheEntryOptions
                {
                    AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(30)
                });
        }

        return item;
    }
}
```

## Troubleshooting Guide

### Common Issues and Solutions

#### 1. Database Connection Issues

```bash
# Check if PostgreSQL container is running
docker ps | grep postgres

# Check connection string in appsettings.json
# Verify database is created and accessible

# Reset database
dotnet ef database drop --context CatalogContext
dotnet ef database update --context CatalogContext
```

#### 2. Authentication Issues

```bash
# Clear browser cookies and tokens
# Check Identity Server is running on correct port
# Verify client configuration in Config.cs
# Check redirect URIs match exactly
```

#### 3. Event Bus Issues

```bash
# Check RabbitMQ container status
docker logs rabbitmq-container-name

# Verify event handler registration
# Check for serialization issues in events
# Monitor message queues in RabbitMQ management UI
```

#### 4. Build Issues

```bash
# Clean solution
dotnet clean

# Restore packages
dotnet restore

# Check for missing workloads
dotnet workload restore

# Rebuild
dotnet build
```

This implementation guide provides the foundation for developing and maintaining the eShop application effectively. Follow these patterns and practices to ensure consistency and quality across the codebase.