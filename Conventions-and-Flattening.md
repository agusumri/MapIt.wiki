# Conventions and Flattening

When you write `cfg.CreateMap<Customer, CustomerDto>()` without any extra configuration, MapIt fills each destination property by finding a matching source member. This page lists the matching rules, in the order they're tried.

## 1. Same name

`Name` maps from `Name`. The comparison ignores case, so `name` matches too. Properties and public fields both count.

## 2. `Get` methods

A destination `FullName` is filled from a parameterless method `GetFullName()`, or from `FullName()`.

```csharp
public class Customer { public string GetFullName() => FirstName + " " + LastName; ... }
public class CustomerDto { public string FullName { get; set; } }
```

## 3. Flattening

A destination name made of several words is split, and the parts are followed through nested objects:

| Destination property | Filled from |
|---|---|
| `AddressCity` | `Address.City` |
| `CustomerAddressStreet` | `Customer.Address.Street` |
| `OrdersCount` | `Orders.Count` |

If something along the way is null (for example `Address` is null), the property gets its default value. No `NullReferenceException` is thrown.

The reverse, writing `AddressCity` back into `Address.City`, is called **unflattening** and happens with `ReverseMap()`. See [Customizing Members](Customizing-Members#reversemap).

## 4. Naming conventions

When the two sides use different naming styles, tell MapIt:

```csharp
public class SnakeSource { public string first_name { get; set; } }
public class PascalDest  { public string FirstName  { get; set; } }

var config = new MapperConfiguration(cfg =>
{
    cfg.SourceMemberNamingConvention = new LowerUnderscoreNamingConvention();
    cfg.DestinationMemberNamingConvention = new PascalCaseNamingConvention();
    cfg.CreateMap<SnakeSource, PascalDest>();
});
```

Available conventions: `ExactMatchNamingConvention` (default), `PascalCaseNamingConvention`, `LowerUnderscoreNamingConvention`.

## 5. Prefixes and postfixes

Legacy code often decorates names. Recognize the decoration so it's ignored:

```csharp
public class LegacySource { public string strName { get; set; } }
public class ModernDest   { public string Name { get; set; } }

cfg.RecognizePrefixes("str");          // on source names
cfg.RecognizeDestinationPrefixes("Dto"); // on destination names
cfg.RecognizePostfixes("Field");
cfg.CreateMap<LegacySource, ModernDest>();
```

## 6. Replacing parts of names

For spelling differences or translated words:

```csharp
public class Flight    { public string Airlina { get; set; } }
public class FlightDto { public string Airline { get; set; } }

cfg.ReplaceMemberName("Airline", "Airlina");
cfg.CreateMap<Flight, FlightDto>();
```

## 7. `IncludeMembers`: flatten a whole related object

When many destination properties come from one child object, list that child instead of mapping each property:

```csharp
public class Shipment    { public string Code { get; set; } public Address Destination { get; set; } }
public class ShipmentDto { public string Code { get; set; } public string City { get; set; } public string Street { get; set; } }

cfg.CreateMap<Shipment, ShipmentDto>().IncludeMembers(s => s.Destination);
cfg.CreateMap<Address, ShipmentDto>();
```

`City` and `Street` are now taken from `Destination`. Members that match directly on `Shipment` (here `Code`) still win.

## 8. Extension methods as source members

Methods you wrote as extension methods can feed properties too:

```csharp
public static class CustomerExtensions
{
    public static int OrderCount(this Customer c) => c.Orders.Count;
}

cfg.IncludeSourceExtensionMethods(typeof(CustomerExtensions));
cfg.CreateMap<Customer, Summary>();   // Summary.OrderCount <- customer.OrderCount()
```

Only public, non-generic extension methods that take just the source object are used.

## Excluding members

```csharp
cfg.AddGlobalIgnore("Internal");             // skip every destination property starting with "Internal"
cfg.ShouldMapProperty = p => p.Name != "Id"; // custom filter
```

Explicit configuration (`ForMember`) always wins over these exclusions.

## When nothing matches

The destination property is left at whatever its constructor set, and [Validation](Validation) reports it as unmapped. Use `ForMember` to map it, or `Ignore()` to say it's intentional.
