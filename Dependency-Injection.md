# Dependency Injection

In ASP.NET Core (or any app using `Microsoft.Extensions.DependencyInjection`) you register MapIt once and inject `IMapper` wherever you need it.

## Install

```
dotnet add package MapIt.Extensions.Microsoft.DependencyInjection
```

## Register

```csharp
using MapIt.Extensions.Microsoft.DependencyInjection;

builder.Services.AddMapIt(cfg =>
{
    cfg.CreateMap<Order, OrderDto>();
    cfg.AddProfile<CustomerProfile>();
});
```

Or let MapIt find every `Profile` class (and every `[AutoMap]` class) in your assemblies:

```csharp
builder.Services.AddMapIt(typeof(Program).Assembly);
```

## Use

```csharp
public class OrdersController : ControllerBase
{
    private readonly IMapper _mapper;
    public OrdersController(IMapper mapper) => _mapper = mapper;

    [HttpGet("{id}")]
    public OrderDto Get(int id) => _mapper.Map<OrderDto>(_repository.Find(id));
}
```

## What gets registered

| Service | Lifetime | Notes |
|---|---|---|
| `IConfigurationProvider` | Singleton | The configuration, built once. |
| `IMapper` | Singleton by default | Thread-safe, so a singleton is fine. |
| `IRuntimeMapper` | Same as `IMapper` | The mapper type resolvers receive. |

To use a different lifetime for the mapper (for example so resolvers can use scoped services such as a `DbContext`), pass a `ServiceLifetime`:

```csharp
builder.Services.AddMapIt(cfg => { /* maps */ }, new[] { typeof(Program).Assembly }, ServiceLifetime.Scoped);
```

## Resolvers and converters can use injected services

Any resolver, converter or mapping action you reference **by type** is created through the container. Its constructor can take services:

```csharp
public interface IExchangeRates { decimal ToUsd(decimal eur); }

public class UsdResolver : IValueResolver<Order, OrderUsd, decimal>
{
    private readonly IExchangeRates _rates;
    public UsdResolver(IExchangeRates rates) => _rates = rates;

    public decimal Resolve(Order source, OrderUsd destination, decimal destMember, ResolutionContext context)
        => _rates.ToUsd(source.Total);
}

builder.Services.AddSingleton<IExchangeRates, FixedRates>();
builder.Services.AddMapIt(cfg =>
    cfg.CreateMap<Order, OrderUsd>()
       .ForMember(d => d.Total, o => o.MapFrom<UsdResolver>()));
```

The resolver class itself does not need to be registered. MapIt creates it with its dependencies filled in. See [Resolvers and Converters](Resolvers-and-Converters).

## Configuration that needs services

If building the configuration itself needs a service (for example a settings object), use the overload that passes the `IServiceProvider`:

```csharp
builder.Services.AddMapIt((sp, cfg) =>
{
    var settings = sp.GetRequiredService<MySettings>();
    cfg.MaxCollectionItems = settings.MaxItems;
    cfg.CreateMap<Order, OrderDto>();
});
```

## Without a container

You don't need DI at all. Create the configuration once and keep the mapper in a static field:

```csharp
public static class Mapping
{
    public static readonly IMapper Mapper = new MapperConfiguration(cfg =>
    {
        cfg.CreateMap<Order, OrderDto>();
    }).CreateMapper();
}
```
