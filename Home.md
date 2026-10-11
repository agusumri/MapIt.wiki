# MapIt

MapIt copies data from one object to another so you don't have to write the same `dto.Name = entity.Name;` lines over and over.

A typical use: your database returns `Customer` entities, but your API should return `CustomerDto` objects without internal fields. You tell MapIt once that `Customer` maps to `CustomerDto`. After that, one call does the copying:

```csharp
CustomerDto dto = mapper.Map<CustomerDto>(customer);
```

MapIt matches properties by name, follows nested objects, maps lists, converts enums and numbers, and lets you override anything that doesn't line up.

## Where to start

New to MapIt? Read these two pages first:

1. [Getting Started](Getting-Started): install, first mapping, and the basic workflow.
2. [Dependency Injection](Dependency-Injection): using MapIt in ASP.NET Core.

Then look up features as you need them:

| I want to... | Page |
|---|---|
| Understand how properties are matched automatically | [Conventions and Flattening](Conventions-and-Flattening) |
| Change how a single property is filled | [Customizing Members](Customizing-Members) |
| Put reusable logic (lookups, calculations, formatting) in a class | [Resolvers and Converters](Resolvers-and-Converters) |
| Map lists, dictionaries, enums or `dynamic` objects | [Collections, Enums and Conversions](Collections-Enums-and-Conversions) |
| Map class hierarchies or generic types like `Page<T>` | [Inheritance and Generics](Inheritance-and-Generics) |
| Configure maps with attributes instead of code | [Attributes](Attributes) |
| Query a database and get DTOs directly | [Projection and Queries](Projection-and-Queries) |
| Organize configuration, profiles and options | [Configuration and Profiles](Configuration-and-Profiles) |
| Catch mapping mistakes at startup | [Validation](Validation) |
| Clone objects, track changes, map asynchronously | [Extra Features](Extra-Features) |
| Generate mapping code at compile time (fastest, AOT) | [Source Generator](Source-Generator) |
| Know what MapIt protects you from | [Safety and Defaults](Safety-and-Defaults) |
| See how fast it is | [Performance](Performance) |
| Fix a problem | [Troubleshooting](Troubleshooting) |

## Packages

| Package | Use it for |
|---|---|
| `MapIt` | The mapper itself. |
| `MapIt.Extensions.Microsoft.DependencyInjection` | `services.AddMapIt(...)` for ASP.NET Core and other DI apps. |
| `MapIt.SourceGenerator` | Optional. Generates mapping code at compile time. |

MapIt runs on .NET 10, .NET 8 and .NET Standard 2.0, and is MIT licensed.
