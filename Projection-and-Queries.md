# Projection and Queries

## The problem `ProjectTo` solves

This loads **every column** of every blog, plus its related data, then throws most of it away:

```csharp
var dtos = db.Blogs.Include(b => b.Author).ToList().Select(b => mapper.Map<BlogDto>(b)).ToList();
```

`ProjectTo` turns your map into part of the database query, so only the columns the DTO needs are selected:

```csharp
List<BlogDto> dtos = mapper.ProjectTo<BlogDto>(db.Blogs)
                           .Where(b => b.AuthorName == "Ana")
                           .ToList();
```

MapIt builds a `Select(b => new BlogDto { Title = b.Title, AuthorName = b.Author.Name, ... })` expression. Entity Framework (or any LINQ provider) turns it into SQL. You can keep adding `Where`, `OrderBy`, `Skip` and `Take` after `ProjectTo`. They run in the database too.

## What can be projected

| Works in `ProjectTo` | Example |
|---|---|
| Matching names | `Title` ← `Title` |
| Flattening | `AuthorName` ← `Author.Name` |
| Simple `MapFrom` expressions | `o.MapFrom(s => s.Author.Name)` |
| Nested objects with their own map | `Author` → `AuthorDto` |
| Collections with an element map | `Posts` → `List<PostDto>` |
| Safe numeric and nullable conversions | `int` → `long`, `int?` → `int` |
| Explicit expansion | see below |

| Does **not** work in `ProjectTo` | Why |
|---|---|
| Resolvers and converters | They are C# code; a database can't run them. |
| `MapFrom` with a function (not an expression) | Same reason. |
| `ConvertUsing`, `ConstructUsing`, `BeforeMap`, `AfterMap`, conditions | Same reason. |

If a map uses something from the second table, `ProjectTo` throws a clear `MapItMappingException` naming the member. It never quietly loads everything into memory instead. For those maps, load the entities and use `mapper.Map`.

A good pattern is to keep **separate, simple maps for queries** and richer maps for in-memory work.

## Explicit expansion

Large child collections can be left out unless a caller asks for them:

```csharp
cfg.CreateMap<Blog, BlogDto>().ForMember(d => d.Posts, o => o.ExplicitExpansion());

mapper.ProjectTo<BlogDto>(db.Blogs);                    // Posts not loaded
mapper.ProjectTo<BlogDto>(db.Blogs, null, d => d.Posts); // Posts included
```

## Querying by DTO properties: `UseAsDataSource`

Sometimes the filter is written in terms of the DTO, for example in a generic grid or an API that accepts DTO field names. `UseAsDataSource` translates the filter to entity terms first, then projects:

```csharp
cfg.CreateMap<Blog, BlogSummary>()
   .ForMember(d => d.Name,   o => o.MapFrom(s => s.Title))
   .ForMember(d => d.Number, o => o.MapFrom(s => s.Id));

List<BlogSummary> result = db.Blogs
    .UseAsDataSource(mapper)
    .For<BlogSummary>()
    .Where(s => s.Number > 1)    // written against the DTO...
    .ToQueryable()               // ...runs as WHERE Id > 1 in the database
    .ToList();
```

To translate just a filter:

```csharp
Expression<Func<Blog, bool>> filter = mapper.TranslateExpression<BlogSummary, Blog>(s => s.Name == "A");
var blog = db.Blogs.Single(filter);   // WHERE Title = 'A'
```

Only members mapped from plain source members (names, flattening, `MapFrom(s => s.X.Y)`) can be translated.
