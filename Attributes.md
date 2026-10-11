# Attributes

Instead of writing `CreateMap` in code, you can describe a map with attributes on the destination class. This is handy for simple DTOs whose mapping is obvious from the class itself.

## Declare the map: `[AutoMap]`

```csharp
public class Product { public string Name { get; set; } public decimal Price { get; set; } public string Sku { get; set; } }

[AutoMap(typeof(Product), ReverseMap = true)]
public class ProductDto
{
    public string Name { get; set; }

    [SourceMember("Price")]       // fill from Product.Price
    public decimal Cost { get; set; }

    [Ignore]                      // never mapped
    public string Sku { get; set; }

    [NullSubstitute("n/a")]       // fallback when the source is null
    public string Description { get; set; }
}
```

`[AutoMap]` classes are picked up by assembly scanning:

```csharp
var config = new MapperConfiguration(cfg => cfg.AddMaps(typeof(ProductDto).Assembly));
// with DI: services.AddMapIt(typeof(ProductDto).Assembly);
```

`[AutoMap]` options:

| Option | Same as |
|---|---|
| `ReverseMap = true` | `.ReverseMap()` |
| `MaxDepth = n` | `.MaxDepth(n)` |
| `PreserveReferences = true` | `.PreserveReferences()` |
| `IncludeAllDerived = true` | `.IncludeAllDerived()` |
| `TypeConverter = typeof(MyConverter)` | `.ConvertUsing<MyConverter>()` |
| `ConstructUsingServiceLocator = true` | create the destination through the service container |
| `DisableCtorValidation = true` | skip the "can this be constructed?" validation check |

## Member attributes

These work on members of any destination class, whether the map was declared with `[AutoMap]` or `CreateMap`:

| Attribute | Effect |
|---|---|
| `[Ignore]` | Don't map this member. |
| `[SourceMember("Name")]` | Fill from the named source member. Dotted paths like `"Customer.Name"` work. |
| `[NullSubstitute(value)]` | Use `value` when the source is null. |
| `[ValueResolver(typeof(MyResolver))]` | Fill using an `IValueResolver`. |
| `[ValueConverter(typeof(MyConverter))]` | Convert the same-named source member with an `IValueConverter`. |
| `[UseExistingValue]` | Keep the destination's current value. |
| `[MappingOrder(n)]` | Map this member before members with a higher number. |
| `[MapAtRuntime]` | Accepted for compatibility; has no effect. |

Mistakes in attributes, such as a `[SourceMember]` name that doesn't exist or a resolver type that doesn't implement the right interface, are reported when the configuration is built, not later while mapping.
