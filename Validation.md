# Validation

A misspelled property name doesn't cause an error. The value just silently stays empty. Validation finds these mistakes at startup instead of in production.

```csharp
var config = new MapperConfiguration(cfg => { /* maps */ });
config.AssertConfigurationIsValid();
```

Put it in a unit test, or call it once at startup in development:

```csharp
[Fact]
public void Mapping_configuration_is_valid()
{
    var config = new MapperConfiguration(cfg => cfg.AddMaps(typeof(OrderProfile).Assembly));
    config.AssertConfigurationIsValid();
}
```

## What is checked

All problems in all maps are collected and reported together in a single `MapItConfigurationException`:

| Check | Meaning | How to fix |
|---|---|---|
| Unmapped destination members | A destination property has no matching source member. | `ForMember(... MapFrom ...)` or `ForMember(... Ignore())` |
| Construction | The destination can't be created (no public parameterless constructor and no matching constructor). | `ConstructUsing`, `ForCtorParam`, or `.DisableCtorValidation()` |
| Missing nested maps | A member is a complex type (e.g. `Address` to `AddressDto`) with no map for it. | Add `CreateMap<Address, AddressDto>()` |
| Custom rules | Your own checks registered with `cfg.Validator(...)`. | — |

Maps that use a type converter (`ConvertUsing`) are not checked member by member.

A custom rule runs once per map. Throw to report a problem; the message is included in the error:

```csharp
cfg.Validator(ctx =>
{
    if (ctx.TypeMap.DestinationType.Name.EndsWith("Entity"))
        throw new InvalidOperationException("Map to entities only from commands.");
});
```

## Reading the error

```csharp
try { config.AssertConfigurationIsValid(); }
catch (MapItConfigurationException ex)
{
    foreach (var error in ex.Errors)
    {
        Console.WriteLine($"{error.TypeMap.SourceType.Name} -> {error.TypeMap.DestinationType.Name}");
        foreach (var name in error.UnmappedPropertyNames) Console.WriteLine("  unmapped: " + name);
        if (!error.CanConstruct) Console.WriteLine("  cannot construct destination");
    }
}
```

## Choosing what to check per map

```csharp
cfg.CreateMap<Order, OrderDto>();                    // every destination member must be filled (default)
cfg.CreateMap<OrderDto, Order>(MemberList.Source);   // every source member must be used
cfg.CreateMap<Order, OrderRow>(MemberList.None);     // no member checks
```

## Validating part of the configuration

```csharp
config.AssertConfigurationIsValid<OrderProfile>();   // one profile
config.AssertConfigurationIsValid("Reports");        // a profile by name ("<global>" = maps declared on cfg)
```
