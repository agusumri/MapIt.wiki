# Source Generator

The `MapIt.SourceGenerator` package writes the mapping code for you **at compile time**. The result is ordinary C#: as fast as hand-written code, no reflection, and compatible with trimming and Native AOT.

## When to use it

| Use the source generator when | Use the regular mapper when |
|---|---|
| You publish with Native AOT or trimming. | You need resolvers, converters, flattening, `ForMember` rules, `ProjectTo`, etc. |
| A map runs in a very hot path and every nanosecond counts. | You want everything configured in one place. |
| The DTO is a straight copy of the source. | |

You can use both in the same project.

## Install

```
dotnet add package MapIt.SourceGenerator
```

## Use

Write a `partial` class with the `[Mapper]` attribute and declare `partial` methods with one parameter. The generator writes their bodies:

```csharp
using MapIt.Generated;

[Mapper]
public partial class OrderMapper
{
    public partial OrderDto ToDto(Order source);
    public partial LineDto ToDto(OrderLine source);
}

var mapper = new OrderMapper();
OrderDto dto = mapper.ToDto(order);
```

## What it maps

- Settable destination properties are filled from source properties with the same name (ignoring case).
- Nested objects are mapped by calling another method in the same class with the right parameter and return type. Above, `OrderDto.Lines` uses `ToDto(OrderLine)` for each item.
- Lists and arrays (`List<T>`, `T[]`, `IEnumerable<T>`, `IList<T>`, `ICollection<T>`, `IReadOnlyList<T>`, `IReadOnlyCollection<T>`) are mapped item by item.
- Numbers convert to wider numeric types, for example `int` to `long`.
- A null source returns `null`.

## What it doesn't do

The generator only does straight name-to-name copying. It does not support flattening, `ForMember` / `MapFrom`, resolvers, converters, enum-to-string, or validation. Destination properties without a matching source property are skipped silently. For anything beyond a straight copy, use the regular `IMapper`.

To see exactly what was generated, set `<EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>` in your project file and look in `obj/`.
