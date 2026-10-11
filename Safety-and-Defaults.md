# Safety and Defaults

MapIt is built so that a mapping mistake shows up as a clear error, never as a crash, a hang, or quietly wrong data.

## Built-in protections

| Protection | What happens | Setting |
|---|---|---|
| **Depth limit** | Extremely deep or runaway nesting stops with a `MapItMappingException` instead of crashing the process with a `StackOverflowException`. | `cfg.MaxGraphDepth` (default 256) |
| **Self-referencing types** | Types that point to themselves (`Node.Parent`, `Employee.Manager`) automatically get reference tracking and a depth limit of 64. Cycles map correctly and terminate. | override with `.MaxDepth(n)` |
| **Collection limit** | Reading more than this many items from one source collection stops with an error, so an endless sequence can't hang your app. | `cfg.MaxCollectionItems` (default 1,000,000) |
| **No silent failures** | Exceptions from your resolvers, converters, conditions and actions are never swallowed. They surface as `MapItMappingException` with your exception inside. | — |
| **Missing maps are errors** | Mapping two classes with no map between them throws "Missing type map configuration". You never get an empty DTO by accident. | — |
| **No data in error messages** | Errors name types and members, never the values, so personal data doesn't leak into logs. | — |
| **Locked configuration** | The configuration can't change after it's built, so one mapper can be used from many threads at once. | — |

## Cycles and shared references

```csharp
var node = new Node { Name = "root" };
node.Parent = node;                     // points to itself

NodeDto dto = mapper.Map<NodeDto>(node);
// dto.Parent == dto: the cycle is preserved, no infinite loop
```

To get the same reference tracking on a type that isn't self-referencing, for example to keep two references to the same object as one in the result, use `.PreserveReferences()`:

```csharp
cfg.CreateMap<Order, OrderDto>().PreserveReferences();
```

Reference tracking compares objects by identity, so your `Equals` or `GetHashCode` overrides are never called.

## Limiting depth on purpose

`MaxDepth(n)` cuts off a recursive structure after `n` levels. Deeper levels are set to `null` (inside a list, the items at the cut-off level are `null`):

```csharp
cfg.CreateMap<Category, CategoryDto>().MaxDepth(3);   // a tree: keep three levels
```

## Defaults at a glance

| Situation | Default result | Change with |
|---|---|---|
| Source collection is null | empty collection | `cfg.AllowNullCollections = true` |
| Source object or string is null | `null` | `cfg.AllowNullDestinationValues = false`, or `DoNotAllowNull()` per member |
| Source `int?` is null, destination is `int` | `0` | — |
| Destination member has no source | left as constructed, reported by [Validation](Validation) | `ForMember` |
| Same pair declared twice | error at startup | `cfg.AllowAdditiveTypeMapCreation = true` |
| Mapping a type to itself without a map | the same instance is returned | `CreateMap<T, T>()` or `mapper.Clone(...)` |
