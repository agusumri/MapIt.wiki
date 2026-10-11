# Getting Started

## Install

```
dotnet add package MapIt
```

## The idea in one minute

You have a source class (often an entity) and a destination class (often a DTO):

```csharp
public class Customer
{
    public int Id { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public Address Address { get; set; }
    public List<Order> Orders { get; set; } = new();
    public string GetFullName() => FirstName + " " + LastName;
}

public class Address { public string Street { get; set; } public string City { get; set; } }
public class Order   { public int Id { get; set; } public decimal Total { get; set; } public OrderStatus Status { get; set; } }
public enum OrderStatus { New, Paid, Shipped }

public class CustomerDto
{
    public int Id { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string FullName { get; set; }     // filled from GetFullName()
    public string AddressCity { get; set; }  // filled from Address.City
    public List<OrderDto> Orders { get; set; }
}

public class OrderDto { public int Id { get; set; } public decimal Total { get; set; } public string Status { get; set; } }
```

You describe which types map to which, once:

```csharp
using MapIt;

var config = new MapperConfiguration(cfg =>
{
    cfg.CreateMap<Customer, CustomerDto>();
    cfg.CreateMap<Order, OrderDto>();
});

config.AssertConfigurationIsValid();   // optional, but catches mistakes early
IMapper mapper = config.CreateMapper();
```

Then map whenever you need to:

```csharp
CustomerDto dto = mapper.Map<CustomerDto>(customer);
```

No property was configured by hand, yet:

- `Id`, `FirstName`, `LastName` are copied because the names match.
- `FullName` comes from `GetFullName()`. A method called `Get` + name counts as a match.
- `AddressCity` comes from `Address.City`. This is called **flattening**.
- `Orders` is a list of `OrderDto` because a map for `Order` → `OrderDto` exists.
- `Status` becomes the string `"Paid"` because enums convert to strings automatically.

See [Conventions and Flattening](Conventions-and-Flattening) for every matching rule.

## The three objects you work with

| Object | What it is | How long it lives |
|---|---|---|
| `MapperConfiguration` | All your mapping rules, checked and locked when created. | Create once at startup. |
| `IMapper` | Does the mapping. Thread-safe. | Create once from the configuration and reuse it. |
| `CreateMap<TSource, TDestination>()` | One rule: "objects of this type map to that type". | Declared inside the configuration. |

Creating the configuration is the expensive part. Do it once at startup, not per request.

## Mapping into an existing object

To update an object you already have, for example an entity loaded from the database, pass it as the second argument:

```csharp
var existing = await db.Orders.FindAsync(id);
mapper.Map(orderDto, existing);   // copies values into `existing` and returns it
```

## Organizing maps in profiles

As the number of maps grows, group them into `Profile` classes:

```csharp
public class OrderProfile : Profile
{
    public OrderProfile()
    {
        CreateMap<Order, OrderDto>();
    }
}

var config = new MapperConfiguration(cfg => cfg.AddProfile<OrderProfile>());

// or pick up every Profile in the assemblies of the given types:
var config2 = new MapperConfiguration(cfg => cfg.AddMaps(new[] { typeof(OrderProfile) }));
```

## Next steps

- Using ASP.NET Core? Continue with [Dependency Injection](Dependency-Injection).
- A property doesn't map the way you want? See [Customizing Members](Customizing-Members).
