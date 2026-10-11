# Performance

MapIt compiles each map into fast code the first time it's used. After that, mapping costs about the same as copying properties by hand.

## Numbers

Measured with BenchmarkDotNet on .NET 8: a customer with an address and 10 orders.

| Approach | Time per map | Memory per map |
|---|---|---|
| Hand-written code | 149 ns | 712 B |
| MapIt source generator | 243 ns | 904 B |
| **MapIt `mapper.Map`** | **268 ns** | **712 B** |
| MapIt `mapper.Map`, single flat object | 56 ns | 48 B |

The first call for each map pays a one-time compilation cost of a few milliseconds.

## Tips

- **Create the configuration once.** Building `MapperConfiguration` is the expensive step. Keep it, and the mapper, as a singleton (DI does this for you).
- **Validate in a test, not on every startup.** `AssertConfigurationIsValid()` walks every map; it's meant for tests and development.
- **Use `ProjectTo` for database queries.** Selecting only the needed columns usually saves far more time than any mapper optimization. See [Projection and Queries](Projection-and-Queries).
- **Use the [Source Generator](Source-Generator)** for the hottest straight-copy maps, or when publishing with Native AOT.
- **What keeps the fast path:** names, flattening, nested maps, lists and simple conversions. Resolvers, conditions and other custom options still work, and only those individual members take a slightly slower path.
- **Per-call options cost a little.** `opt => ...` arguments and interceptors add a small overhead per call. Use them where you need them.
