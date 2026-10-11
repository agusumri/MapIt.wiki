# Troubleshooting

## "Missing type map configuration or unsupported mapping: A -> B"

There's no map from `A` to `B`, and MapIt can't convert between them on its own.

- Add `cfg.CreateMap<A, B>()`.
- If `A` → `B` is a **nested** member or list item, the map for that inner pair is the one missing, not the outer one.
- If the map lives in a profile, check that the profile is added (`AddProfile` or `AddMaps`).

## A property stays empty

Nothing matched it by name. Run `config.AssertConfigurationIsValid()`: it lists every unmapped member. Then either map it:

```csharp
.ForMember(d => d.Total, o => o.MapFrom(s => s.Amount))
```

or tell MapIt it's intentional with `o.Ignore()`. Check [Conventions and Flattening](Conventions-and-Flattening) for the matching rules.

## `DuplicateTypeMapConfigurationException`

The same source/destination pair is declared twice, often once in `cfg` and once in a profile. Remove one, or set `cfg.AllowAdditiveTypeMapCreation = true` to merge them.

## "Maximum mapping depth of N exceeded"

The object graph is nested deeper than `cfg.MaxGraphDepth` (256 by default). Usually that's a cycle in a type MapIt didn't recognize as self-referencing. Add `.PreserveReferences()` or `.MaxDepth(n)` to the map, or raise `MaxGraphDepth` if the depth is real.

## "Collection budget of N exceeded"

A source collection produced more than `cfg.MaxCollectionItems` items. That's often an endless `IEnumerable` (a generator method that never stops). Raise the limit if the size is real.

## `ProjectTo` throws "cannot be projected to a query"

The map uses something a database can't run, such as a resolver, converter, function-based `MapFrom` or `AfterMap`. Use a simpler map for queries, or load the data first and then call `mapper.Map`. See [Projection and Queries](Projection-and-Queries).

## A member configured with `MapFromAsync` is null

`MapFromAsync` members are only filled by `await mapper.MapAsync(...)`. A plain `mapper.Map` leaves them at their default.

## A list in my DTO is empty instead of null

That's the default (`AllowNullCollections = false`), so your code doesn't need null checks. Set `cfg.AllowNullCollections = true` to keep nulls.

## Changes to configuration don't take effect

The configuration is locked when `new MapperConfiguration(...)` returns. Put all `CreateMap` calls and options inside the configuration action.

## My exception is wrapped

Errors thrown inside resolvers, converters or actions arrive as `MapItMappingException`. Your original exception is in `InnerException`. `ex.Types`, `ex.TypeMap` and `ex.MemberMap` tell you where it happened.

## Something else

Open an issue at [github.com/agusumri/MapIt/issues](https://github.com/agusumri/MapIt/issues) with the two classes, the configuration, and the full exception message.
