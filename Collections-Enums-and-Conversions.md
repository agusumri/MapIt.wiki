# Collections, Enums and Conversions

## Lists, arrays and dictionaries

You only map element types. Collections of them work automatically:

```csharp
cfg.CreateMap<Order, OrderDto>();

OrderDto[] array      = mapper.Map<OrderDto[]>(orders);
List<OrderDto> list   = mapper.Map<List<OrderDto>>(orders);
IEnumerable<OrderDto> seq = mapper.Map<IEnumerable<OrderDto>>(orders);
var dict = mapper.Map<Dictionary<string, OrderDto>>(ordersByCode);   // keys and values are mapped
```

The source can be any `IEnumerable<T>`. Supported destinations include arrays, `List<T>`, `IList<T>`, `ICollection<T>`, `IEnumerable<T>`, `IReadOnlyList<T>`, `HashSet<T>`, dictionaries, and any class with a parameterless constructor and an `Add` method. Interface destinations get a `List<T>`.

### Null collections

By default a null source collection becomes an **empty** destination collection, so you never have to null-check lists in your DTOs. To keep nulls:

```csharp
cfg.AllowNullCollections = true;
```

### Updating an existing collection by key

When you map a list onto a list that already exists, such as entity children loaded by Entity Framework, you normally want to update the matching items rather than replace them all. Tell MapIt how to match:

```csharp
cfg.CreateMap<Line, LineEntity>()
   .EqualityComparison((src, dest) => src.ProductId == dest.ProductId);

mapper.Map(incomingLines, cart.Lines);
```

Result:
- Items with a matching key are **updated in place**, so the same object instances are kept. That matters for change tracking.
- New items are **added**.
- Existing items with no match are **removed**.

## Enums

Enums map automatically:

| From | To | Rule |
|---|---|---|
| enum | another enum | by name (ignoring case), then by number |
| enum | string | the name, e.g. `"Paid"` |
| string | enum | parses names (ignoring case) and numbers |
| enum | number | the underlying value |
| number | enum | the matching value |

When names differ between two enums, list the pairs:

```csharp
public enum Status { Active, Inactive }
public enum State  { Enabled, Disabled }

cfg.CreateMap<Status, State>().ConvertUsingEnumMapping(o => o
    .MapValue(Status.Active,   State.Enabled)
    .MapValue(Status.Inactive, State.Disabled));
```

Values you don't list still use the by-name, then by-number rule.

## Built-in conversions

These work without any configuration:

- Numbers to other number types. Text and numbers use the invariant culture, so `"1.5"` parses the same on every machine.
- `string` to and from `Guid`, `DateTime`, `DateTimeOffset`, `TimeSpan`, `bool` and numbers.
- Anything to `string`, via `ToString()`.
- `T` to `T?` and `T?` to `T`. A null becomes the default value.
- Your own `implicit` or `explicit` conversion operators.

For anything else, add a [type converter](Resolvers-and-Converters#type-converter).

## Dynamic objects (`ExpandoObject`)

Map a class to a property bag and back, for example for JSON or scripting scenarios:

```csharp
IDictionary<string, object> bag = mapper.Map<Order, ExpandoObject>(order);   // bag["Id"], bag["Total"], ...

dynamic input = new ExpandoObject();
input.Id = 8;
input.Total = 2.5m;
Order o = mapper.Map<ExpandoObject, Order>((ExpandoObject)input);
```

No `CreateMap` is needed. Keys are matched to property names ignoring case.
