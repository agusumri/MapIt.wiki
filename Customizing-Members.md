# Customizing Members

When a destination property can't be matched by convention, or should be computed differently, configure it with `ForMember`.

```csharp
cfg.CreateMap<Person, PersonDto>()
    .ForMember(d => d.Name,     o => o.MapFrom(s => s.First + " " + s.Last))
    .ForMember(d => d.IsAdult,  o => o.MapFrom(s => s.Age >= 18))
    .ForMember(d => d.Nickname, o => o.NullSubstitute("(none)"))
    .ForMember(d => d.Notes,    o => o.Condition(s => s.Notes != null && s.Notes.Length < 50))
    .ForMember(d => d.Internal, o => o.Ignore());
```

## Member options

| Option | Use it when | Example |
|---|---|---|
| `MapFrom(s => ...)` | The value comes from a different member or a calculation. | `o.MapFrom(s => s.Price * s.Qty)` |
| `MapFrom("A.B")` | Same, with the source path as text. | `o.MapFrom("Customer.Name")` |
| `MapFrom((s, d, member, ctx) => ...)` | You need the destination, current value or per-call data. | see [Items](Resolvers-and-Converters#passing-data-per-call) |
| `MapFrom<TResolver>()` | The logic is reusable or needs services. | see [Resolvers](Resolvers-and-Converters) |
| `Ignore()` | The destination property should not be touched. | `o.Ignore()` |
| `Condition(s => ...)` | Only copy the value when a rule holds. Checked after the value is read. | `o.Condition(s => s.Age > 0)` |
| `PreCondition(s => ...)` | Like `Condition`, but checked before the value is read (skip expensive work). | `o.PreCondition(s => s.IsLoaded)` |
| `NullSubstitute(x)` | Use a fallback value when the source is null. | `o.NullSubstitute("n/a")` |
| `AddTransform(v => ...)` | Clean up the value before assigning it. | `o.AddTransform(v => v.Trim())` |
| `UseDestinationValue()` | When mapping onto an existing object, map into the nested object or list it already has instead of replacing it. Simple values are left as they are. | `o.UseDestinationValue()` |
| `AllowNull()` / `DoNotAllowNull()` | Override the null rules for this one member. | `DoNotAllowNull()` creates an empty object instead of null |
| `SetMappingOrder(n)` | One member must be mapped before another. Lower numbers go first. | `o.SetMappingOrder(1)` |

Several options can be combined in one block:

```csharp
.ForMember(d => d.Name, o =>
{
    o.MapFrom(s => s.First);
    o.AddTransform(v => v.Trim());
})
```

`MapFrom(s => s.A.B)` is null-safe. If `A` is null, the member gets its default value instead of throwing.

## Every member at once

```csharp
cfg.CreateMap<Order, OrderDto>()
   .ForAllMembers(o => o.Condition((src, dest, value) => value != null));   // copy only non-null values
```

## Nested destination paths: `ForPath`

`ForMember` targets a direct property. `ForPath` reaches into nested objects and creates them when they're null:

```csharp
public class Flat   { public string City { get; set; } }
public class Nested { public AddressView Location { get; set; } }

cfg.CreateMap<Flat, Nested>()
   .ForPath(d => d.Location.City, o => o.MapFrom(s => s.City))
   .ForMember(d => d.Location, o => o.Ignore());   // don't also map Location by convention
```

## Constructors

Destinations with constructor parameters work automatically: parameters are matched by name, like properties. When names differ, use `ForCtorParam`:

```csharp
public class Money
{
    public Money(decimal amount, string currency) { Amount = amount; Currency = currency; }
    public decimal Amount { get; }
    public string Currency { get; }
}

cfg.CreateMap<Price, Money>()
   .ForCtorParam("amount",   o => o.MapFrom(s => s.Value))
   .ForCtorParam("currency", o => o.MapFrom(s => s.Code));
```

To build the object yourself:

```csharp
cfg.CreateMap<Price, Money>().ConstructUsing((s, ctx) => new Money(s.Value, s.Code));
```

## Before and after mapping

Run code around a map, for example to normalize input or set audit fields:

```csharp
cfg.CreateMap<Person, Audit>()
   .BeforeMap((src, dest) => src.First = src.First?.Trim())
   .AfterMap((src, dest) => dest.MappedAt = DateTime.UtcNow);
```

For reusable logic, put it in a class implementing `IMappingAction<TSource, TDestination>` and use `.AfterMap<MyAction>()`. Actions can also be set for a single call:

```csharp
mapper.Map<Person, Audit>(person, opt => opt.AfterMap((s, d) => d.Source = "import"));
```

## ReverseMap

`ReverseMap()` creates the opposite map, so you can go back from DTO to entity:

```csharp
cfg.CreateMap<Customer, CustomerDto>().ReverseMap();
cfg.CreateMap<Order, OrderDto>().ReverseMap();

var customer = mapper.Map<Customer>(new CustomerDto { FirstName = "Ana", AddressCity = "Braga" });
// customer.Address.City == "Braga"; Address was created for you (unflattening)
```

You can keep configuring the reverse map after the call, for example `.ReverseMap().ForMember(...)`.

## Source members to skip in validation

With `CreateMap<,>(MemberList.Source)`, validation checks that every source member is used. Exclude the ones that are intentionally unused:

```csharp
cfg.CreateMap<Order, OrderDto>(MemberList.Source)
   .ForSourceMember(s => s.InternalNotes, o => o.DoNotValidate());
```
