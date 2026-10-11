# Resolvers and Converters

`MapFrom(s => ...)` is fine for short expressions. When the logic grows, needs services, or is reused in many maps, move it into a class. MapIt has four kinds:

| Interface | Produces | Use it for |
|---|---|---|
| `IValueResolver<TSource, TDestination, TMember>` | One destination member from the whole source. | Calculations using several source members. |
| `IMemberValueResolver<TSource, TDestination, TSourceMember, TMember>` | One destination member from one chosen source member. | A lookup or calculation reused for different source members. |
| `IValueConverter<TSourceMember, TMember>` | Converts one value to another type. | Formatting: dates to strings, codes to names. |
| `ITypeConverter<TSource, TDestination>` | The whole destination object. | Types MapIt should not map member by member, such as `string` to `List<int>`. |

## Value resolver

```csharp
public class GrossResolver : IValueResolver<Invoice, InvoiceDto, decimal>
{
    public decimal Resolve(Invoice source, InvoiceDto destination, decimal destMember, ResolutionContext context)
        => source.Net * (1 + source.TaxRate);
}

cfg.CreateMap<Invoice, InvoiceDto>()
   .ForMember(d => d.Gross, o => o.MapFrom<GrossResolver>());   // or o.MapFrom(new GrossResolver())
```

Using the type form (`MapFrom<GrossResolver>()`) creates a fresh resolver per mapping call. With DI, it receives constructor-injected services. See [Dependency Injection](Dependency-Injection#resolvers-and-converters-can-use-injected-services).

## Member value resolver

The resolver gets the value of the source member you choose:

```csharp
public class CustomerNameResolver : IMemberValueResolver<Invoice, InvoiceDto, string, string>
{
    public string Resolve(Invoice source, InvoiceDto destination, string sourceMember, string destMember, ResolutionContext context)
        => sourceMember == "C1" ? "Contoso" : "Unknown";
}

cfg.CreateMap<Invoice, InvoiceDto>()
   .ForMember(d => d.CustomerName, o => o.MapFrom<CustomerNameResolver, string>(s => s.CustomerCode));
```

## Value converter

```csharp
public class IsoDateConverter : IValueConverter<DateTime, string>
{
    public string Convert(DateTime sourceMember, ResolutionContext context) => sourceMember.ToString("yyyy-MM-dd");
}

cfg.CreateMap<Invoice, InvoiceDto>()
   .ForMember(d => d.IssuedOn, o => o.ConvertUsing(new IsoDateConverter(), s => s.IssuedOn));
```

If you leave out the source member, the converter receives the source member with the same name as the destination.

## Type converter

Replaces member-by-member mapping for a type pair completely:

```csharp
public class CsvConverter : ITypeConverter<string, List<int>>
{
    public List<int> Convert(string source, List<int> destination, ResolutionContext context)
        => source.Split(',').Select(int.Parse).ToList();
}

cfg.CreateMap<string, List<int>>().ConvertUsing(new CsvConverter());   // or .ConvertUsing<CsvConverter>()
cfg.CreateMap<string, Guid>().ConvertUsing(s => Guid.Parse(s));         // or just a function
```

Once registered, the converter is used everywhere that pair appears, including nested members and list items.

## Passing data per call

Sometimes a value isn't in the source object, for example the current user or a culture. Pass it with `Items`:

```csharp
cfg.CreateMap<Invoice, InvoiceDto>()
   .ForMember(d => d.CustomerName, o => o.MapFrom((s, d, member, ctx) => (string)ctx.Items["user"]));

var dto = mapper.Map<Invoice, InvoiceDto>(invoice, opt => opt.Items["user"] = currentUser.Name);
```

`ctx` (`ResolutionContext`) is also handed to every resolver and converter. `ctx.Mapper` lets them map nested objects using the same settings.

## Where errors go

If a resolver, converter, condition or action throws, the mapping stops with a `MapItMappingException`. Your exception is its `InnerException`, and it tells you which map and member failed. Errors are never silently swallowed.
