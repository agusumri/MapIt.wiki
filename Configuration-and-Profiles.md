# Configuration and Profiles

All mapping rules live in a `MapperConfiguration`. It is built once, checked, and then **locked**. Changes made afterwards have no effect, which is what makes the mapper safe to share between threads.

```csharp
var config = new MapperConfiguration(cfg =>
{
    cfg.CreateMap<Order, OrderDto>();
});
IMapper mapper = config.CreateMapper();
```

## Profiles

A `Profile` is a class that groups related maps. Use one per feature or module to keep things tidy.

```csharp
public class OrderProfile : Profile
{
    public OrderProfile()
    {
        CreateMap<Order, OrderDto>();
        CreateMap<OrderLine, OrderLineDto>();
    }
}
```

Ways to add profiles:

```csharp
cfg.AddProfile<OrderProfile>();                    // by type
cfg.AddProfile(new OrderProfile());                // by instance
cfg.AddMaps(typeof(OrderProfile).Assembly);        // every Profile and [AutoMap] class in an assembly
cfg.AddMaps(new[] { typeof(OrderProfile) });       // assemblies of these marker types
cfg.CreateProfile("Reports", p => p.CreateMap<Order, OrderRow>());   // inline, named
```

`AddMaps` only picks up concrete, non-generic profiles with a public parameterless constructor.

Settings made inside a profile, such as naming conventions or `AllowNullCollections`, apply to that profile's maps only. Settings made on `cfg` apply to every profile that doesn't override them.

## Global options

| Option | Default | What it does |
|---|---|---|
| `cfg.AllowNullCollections` | `false` | `false`: a null source list becomes an empty list. `true`: it stays null. |
| `cfg.AllowNullDestinationValues` | `true` | `false`: a null source creates an empty string or new object instead of null. |
| `cfg.AllowAdditiveTypeMapCreation` | `false` | `false`: declaring the same pair twice is an error. `true`: the later declaration is merged in. |
| `cfg.MaxGraphDepth` | `256` | Deepest nesting allowed before mapping stops with an error. |
| `cfg.MaxCollectionItems` | `1,000,000` | Most items read from one source collection. Stops runaway or infinite sequences. |
| `cfg.SourceMemberNamingConvention` / `DestinationMemberNamingConvention` | exact match | For example `snake_case` to `PascalCase`. See [Conventions](Conventions-and-Flattening). |
| `cfg.RecognizePrefixes(...)` / `RecognizePostfixes(...)` | — | Ignore prefixes such as `str` or `m_` on source names. |
| `cfg.ReplaceMemberName(a, b)` | — | Treat a destination name containing `a` as if it contained `b`. |
| `cfg.AddGlobalIgnore("Prefix")` | — | Never map destination properties starting with `Prefix`. |
| `cfg.ShouldMapProperty = p => ...` | all | Filter which destination properties are mapped by convention. |
| `cfg.ConstructServicesUsing(type => ...)` | `Activator` | How resolver and converter types are created. DI sets this for you. |
| `cfg.AddInterceptor(...)` | — | Run code around every map. See [Extra Features](Extra-Features). |

Example:

```csharp
var config = new MapperConfiguration(cfg =>
{
    cfg.AllowNullCollections = true;
    cfg.AddGlobalIgnore("Internal");
    cfg.MaxGraphDepth = 64;
    cfg.AddProfile<OrderProfile>();
});
```

## Map declarations

```csharp
cfg.CreateMap<Order, OrderDto>();                       // checked against destination members (default)
cfg.CreateMap<Order, OrderDto>(MemberList.Source);      // check that every source member is used
cfg.CreateMap<Order, OrderDto>(MemberList.None);        // don't check members
cfg.CreateMap(typeof(Page<>), typeof(PageDto<>));       // open generic, see Inheritance and Generics
```

The `MemberList` value only affects [Validation](Validation), not how values are mapped.

## Duplicate maps

By default, declaring the same source/destination pair twice throws `DuplicateTypeMapConfigurationException` when the configuration is built. It usually means two profiles disagree. To merge them on purpose:

```csharp
cfg.AllowAdditiveTypeMapCreation = true;
```
