# Inheritance and Generics

## Class hierarchies: `Include`

If a list of `Animal` can contain `Dog` objects, you probably want each `Dog` to become a `DogDto`, not a plain `AnimalDto`. Declare the relationship on the base map:

```csharp
public class Animal { public string Name { get; set; } }
public class Dog : Animal { public bool GoodBoy { get; set; } }
public class AnimalDto { public string Name { get; set; } }
public class DogDto : AnimalDto { public bool GoodBoy { get; set; } }

cfg.CreateMap<Animal, AnimalDto>().Include<Dog, DogDto>();
cfg.CreateMap<Dog, DogDto>();

var dtos = mapper.Map<List<AnimalDto>>(animals);
// dtos[0] is AnimalDto, dtos[1] is DogDto with GoodBoy filled in
```

`IncludeAllDerived()` on the base map does the same for every derived map you declare, without listing them one by one:

```csharp
cfg.CreateMap<Animal, AnimalDto>().IncludeAllDerived();
cfg.CreateMap<Dog, DogDto>();
cfg.CreateMap<Cat, CatDto>();
```

The `Include` call also makes the derived map **inherit** the base map's `ForMember` settings and before/after actions.

## Reusing base configuration: `IncludeBase`

The same inheritance, declared from the derived map's side. Useful when the base map lives in another profile:

```csharp
cfg.CreateMap<Animal, PetDto>().ForMember(d => d.Kind, o => o.MapFrom(s => "animal"));
cfg.CreateMap<Dog, GoodDogDto>().IncludeBase<Animal, PetDto>();

mapper.Map<GoodDogDto>(dog).Kind;   // "animal", inherited from the base map
```

Settings the derived map configures itself take priority over inherited ones.

## Derived source objects without their own map

If you only map the base type, derived objects still map using the base map:

```csharp
cfg.CreateMap<Animal, AnimalDto>();
mapper.Map<AnimalDto>(new Dog { Name = "Rex" });   // works: uses Animal -> AnimalDto
```

This is what makes Entity Framework proxy classes work without extra configuration.

## Destination type override: `As`

To create a specific subtype whenever the base destination is requested:

```csharp
cfg.CreateMap<Animal, AnimalDto>().As<DogDto>();
cfg.CreateMap<Animal, DogDto>();   // the map that actually runs

mapper.Map<AnimalDto>(animal);     // returns a DogDto
```

## Generic types

Declare a map once for all type arguments using `typeof(X<>)`:

```csharp
public class Page<T>    { public List<T> Items { get; set; } public int Total { get; set; } }
public class PageDto<T> { public List<T> Items { get; set; } public int Total { get; set; } }

cfg.CreateMap(typeof(Page<>), typeof(PageDto<>));
cfg.CreateMap<Order, OrderDto>();

PageDto<OrderDto> dto = mapper.Map<PageDto<OrderDto>>(pageOfOrders);
```

The source and destination may use different type arguments (`Page<Order>` to `PageDto<OrderDto>`), as long as the item types have their own map.

Most member options also work on generic maps, using member names as text:

```csharp
cfg.CreateMap(typeof(Page<>), typeof(PageDto<>))
   .ForMember("Total", o => o.MapFrom(typeof(TotalResolver<>)));
```

Options that capture a specific object instance, such as a resolver created with `new`, can't be applied to every closed type. Use the resolver's type instead, as above.
