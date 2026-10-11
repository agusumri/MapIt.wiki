# Extra Features

These go beyond plain mapping. All are optional.

## `TryMap`: map without exceptions

Returns `false` instead of throwing when a map is missing or fails:

```csharp
if (mapper.TryMap<Order, OrderDto>(order, out var dto))
    Send(dto);
else
    LogSkipped(order);
```

## `Clone`: deep copy

Creates a full independent copy of an object, nested objects and lists included:

```csharp
cfg.CreateMap<Order, Order>();   // a map from the type to itself

Order copy = mapper.Clone(original);   // copy != original, copy.Lines != original.Lines
```

A plain `mapper.Map<Order>(order)` with the same map would reuse nested objects. `Clone` always creates new ones.

## `MapOrDefault`: skip the null check

```csharp
OrderDto dto = mapper.MapOrDefault<OrderDto>(maybeNull);              // null when the source is null
OrderDto dto2 = mapper.MapOrDefault(maybeNull, OrderDto.Empty);       // or a fallback you choose
```

## `MapChanges`: update and see what changed

Copies values onto an existing object, but only writes properties whose value actually differs. It also reports each change. This is useful for audit logs, "unsaved changes" warnings, or sending only changed fields:

```csharp
var result = mapper.MapChanges(updatedOrder, existingDto);

if (result.HasChanges)
{
    foreach (var change in result.Changes)
        audit.Add($"{change.MemberName}: {change.OldValue} -> {change.NewValue}");
}
```

`result.Destination` is the same object you passed in, now updated.

## `MapAsync`: members that need `await`

When a value has to be loaded or computed asynchronously (a web service call, a cache lookup), mark the member with `MapFromAsync` and map with `MapAsync`:

```csharp
cfg.CreateMap<Order, OrderView>()
   .ForMember(d => d.ShippingEstimate, o => o.MapFromAsync(async s => await shipping.EstimateAsync(s.Id)));

OrderView view = await mapper.MapAsync<Order, OrderView>(order, cancellationToken);
```

All other members are mapped normally, then the async ones are awaited. A regular `mapper.Map` call leaves async members at their default value, so use `MapAsync` for maps that have them.

For reusable async logic, implement `IAsyncValueResolver<TSource, TDestination, TMember>` and pass an instance to `MapFromAsync`.

## Interceptors: code around every map

An interceptor runs before and after every top-level `Map` call. Typical uses are logging, metrics, auditing, or adding a common field:

```csharp
public class TimingInterceptor : MappingInterceptor
{
    public override object OnAfterMap(MappingInterceptionContext context, object result)
    {
        Metrics.Count($"map.{context.DestinationType.Name}");
        return result;   // return a different object to replace the result
    }
}

cfg.AddInterceptor(new TimingInterceptor());
```

- `OnBeforeMap` returning a non-null object skips the mapping and uses that object as the result, for example from a cache.
- Interceptors run for the call you make, not for each nested object inside it.
- Override only the method you need by deriving from `MappingInterceptor`, or implement `IMappingInterceptor` directly.
