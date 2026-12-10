# LifeTimes
 
**Kanaka.LifeTimes** adds **Timed** and **Conditional** service lifetimes to `Microsoft.Extensions.DependencyInjection`, with async resolution through `ILifeTime.GetRequiredServiceAsync<T>()`.
 
Use it when a service should be reused like a singleton but **recreated after a fixed time** (timed) or **recreated when a runtime check says so** (conditional), without restarting the app or hand-writing a factory/cache wrapper.
 
```bash
dotnet add package Kanaka.LifeTimes
```
 
Requires .NET 10.
 
---
 
## Quick start
 
```csharp
using LifeTimes;
 
var builder = WebApplication.CreateBuilder(args);
 
// 1. Register lifetimes. `sp` is the application's root IServiceProvider,
//    used to build your services' constructor dependencies.
builder.Services.AddLifeTime((sp, options) =>
{
    // Recreated 10 minutes after it was created
    options.AddTimed<IExchangeRates, ExchangeRates>(sp, TimeSpan.FromMinutes(10));
 
    // Recreated whenever ConditionAsync() returns true
    options.AddConditional<IReportingClient, ReportingClient>(sp);
});
 
var app = builder.Build();
 
// 2. Inject ILifeTime (not IExchangeRates) and resolve asynchronously
app.MapGet("/rate/{currency}", async (string currency, ILifeTime lifeTime, CancellationToken ct) =>
{
    var rates = await lifeTime.GetRequiredServiceAsync<IExchangeRates>(ct);
    return rates.Get(currency);
});
 
app.Run();
```
 
The same pattern works in any class:
 
```csharp
public sealed class PriceCalculator(ILifeTime lifeTime)
{
    public async Task<decimal> ConvertAsync(decimal amount, string currency, CancellationToken ct)
    {
        var rates = await lifeTime.GetRequiredServiceAsync<IExchangeRates>(ct);
        return amount * rates.Get(currency);
    }
}
```
 
---
 
## Timed lifetime
 
One instance is shared by all callers until the interval passes. After that, the instance is disposed and the next call to `GetRequiredServiceAsync<T>()` creates a new one.
 
```csharp
builder.Services.AddLifeTime((sp, o) =>
{
    // Type-based: constructor dependencies come from `sp`
    o.AddTimed<IAccessTokenProvider, AccessTokenProvider>(sp, TimeSpan.FromMinutes(55));
 
    // Factory-based: you construct the instance yourself
    o.AddTimed<IReportCache>(() => new ReportCache(capacity: 500), TimeSpan.FromHours(1));
});
```
 
The interval is counted from when the instance was **created**. Resolving the instance does not reset the timer, so the expiry is absolute rather than sliding.
 
## Conditional lifetime
 
The service implements `IConditional`. `ConditionAsync` runs on **every** resolve:
 
- return `true` to **dispose the current instance and create a new one**
- return `false` to keep using the current instance
 
This example recreates a client when its connection string changes in configuration:
 
```csharp
public interface IReportingClient : IConditional
{
    Task<Report> GetReportAsync(int id, CancellationToken ct);
}
 
public sealed class ReportingClient(IOptionsMonitor<ReportingOptions> options) : IReportingClient, IAsyncDisposable
{
    private readonly string _connectionString = options.CurrentValue.ConnectionString;
 
    // true = recreate. Keep this cheap: it runs on every resolve.
    public ValueTask<bool> ConditionAsync(CancellationToken ct)
        => ValueTask.FromResult(options.CurrentValue.ConnectionString != _connectionString);
 
    public Task<Report> GetReportAsync(int id, CancellationToken ct) => /* ... */;
 
    public ValueTask DisposeAsync() => /* close connections */ default;
}
 
builder.Services.AddLifeTime((sp, o) => o.AddConditional<IReportingClient, ReportingClient>(sp));
```
 
## Stopping work when an instance is replaced
 
Every managed instance has a `CancellationToken` that is cancelled when the instance expires or is replaced. Pass it to long-running work so the work stops before the instance is disposed:
 
```csharp
var client = await lifeTime.GetRequiredServiceAsync<IReportingClient>(ct);
var lifetimeToken = lifeTime.GetCancellationToken<IReportingClient>(); // call right after resolving
 
using var linked = CancellationTokenSource.CreateLinkedTokenSource(ct, lifetimeToken);
await client.GetReportAsync(42, linked.Token);
```
 
---
 
## Rules and gotchas
 
- **Resolve through `ILifeTime`, not constructor injection.** Services registered with `AddTimed`/`AddConditional` live in an internal container. Injecting `IExchangeRates` directly into a constructor fails. Inject `ILifeTime` instead.
- **Resolve every time you use the service, and don't cache the instance in a field.** Once an instance expires it is disposed, even if your code still holds a reference to it.
- **Resolve by the service type you registered** (the interface, e.g. `IExchangeRates`), not by the implementation type.
- **Constructor dependencies come from the root provider (`sp`).** Depend on singletons, transients, `IHttpClientFactory` or `IServiceScopeFactory`. Don't depend on scoped services such as an EF Core `DbContext`. In Development, scope validation throws an error if you do.
- **Conditional services must implement `IConditional`.** `true` means *recreate*, not *keep*.
- **`GetCancellationToken<T>()` throws `InvalidOperationException`** if the service hasn't been resolved yet, so call `GetRequiredServiceAsync<T>()` first.
- `GetServiceAsync<T>()` returns `null` for an unregistered type. `GetRequiredServiceAsync<T>()` throws `InvalidOperationException`.
- Instances that implement `IDisposable` or `IAsyncDisposable` are disposed when they expire or are replaced, and when the application shuts down.
- `ILifeTime` is a singleton and thread-safe. Concurrent callers share one instance and never see a half-created replacement.
 
## API at a glance
 
| API | Purpose |
|---|---|
| `IServiceCollection.AddLifeTime((sp, o) => { ... })` | Registers `ILifeTime` and configures lifetimes |
| `o.AddTimed<TService, TImpl>(sp, TimeSpan)` / `o.AddTimed<TService>(sp, TimeSpan)` | Timed lifetime, type-based |
| `o.AddTimed<TService>(Func<TService>, TimeSpan)` | Timed lifetime, factory-based |
| `o.AddConditional<TService, TImpl>(sp)` / `o.AddConditional<TService>(sp)` | Conditional lifetime; `TService : IConditional` |
| `o.AddConditional<TService>(Func<TService>)` | Conditional lifetime, factory-based |
| `ILifeTime.GetRequiredServiceAsync<T>(ct)` | Resolve, throw if not registered |
| `ILifeTime.GetServiceAsync<T>(ct)` | Resolve, `null` if not registered |
| `ILifeTime.GetCancellationToken<T>()` | Token cancelled when the current instance expires or is replaced |
| `IConditional.ConditionAsync(ct)` | Return `true` to recreate the instance |
 
Namespaces: `LifeTimes` (types) and `Microsoft.Extensions.DependencyInjection` (`AddLifeTime`).
 
---
 
## Why: the gap in built-in .NET DI
 
The default container supports three static lifetimes:
 
| Lifetime | Default .NET DI | `Kanaka.LifeTimes` | Behavior | Typical use |
|---|---|---|---|---|
| **Transient** | ✅ | ✅ (standard) | New instance on every resolve | Stateless utilities |
| **Scoped** | ✅ | ✅ (standard) | One per request or scope | EF Core `DbContext` |
| **Singleton** | ✅ | ✅ (standard) | One for the app's lifetime | Loggers, immutable config |
| **Timed** 🆕 | ❌ | ✅ | Shared, then disposed and recreated after an interval | Exchange rates, OAuth tokens, config snapshots, caches |
| **Conditional** 🆕 | ❌ | ✅ | Shared until a runtime condition asks for a new instance | Feature flags, tenant switches, connection failover |
 
Without this library, you would typically use a singleton wrapping `IMemoryCache`, a hand-rolled `Lazy<T>` with a timestamp, or sync-over-async factories (`.GetAwaiter().GetResult()`). LifeTimes handles creation, thread-safe replacement, disposal and async initialization for you.
 
## How it works
 
`ILifeTime` is registered as a singleton in your application's container. It keeps an internal container in which each managed service has an `ITypeLifeTime<T>` singleton. That singleton creates a scope for the current instance and disposes the scope when the instance expires or is replaced.
 
![Working Detail](https://raw.githubusercontent.com/KanakaSoftware/LifeTimes/main/images/working-detail.png)
 
A runnable ASP.NET Core sample lives in [`examples/Web`](https://github.com/KanakaSoftware/LifeTimes/tree/main/examples/Web).
 
## Inspiration
 
The idea came from the podcast [Episode of a Lifetime](https://www.breakpoint.show/podcast/episode-036-episode-of-a-lifetime/) and Andrew Lock's post [Going beyond singleton, scoped, and transient lifetimes](https://andrewlock.net/going-beyond-singleton-scoped-and-transient-lifetimes/).
 
## Getting support
 
For a question, open an issue with the *question* label. For a bug or feature request, open an issue.
