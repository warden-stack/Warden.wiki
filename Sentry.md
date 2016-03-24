**Sentry** instance is responsible for executing all of the configured **[watchers](https://github.com/spetz/Sentry/wiki/Watchers)** in a single **iteration**, that are a part of a loop (infinite by default, but it can be configured - both the interval which is 5 seconds by default, and the total number of iterations). It's defined via the following interface:
```csharp
public interface ISentry
{
    Task StartAsync();
    Task PauseAsync();
    Task StopAsync();
}
```
It can be configured to accept the **[hooks](https://github.com/spetz/Sentry/wiki/Hooks)** (callbacks) both for **Sentry** and **watchers** events (such as completed iteration or when the particular **watcher** returns an error). The example configuration that makes use of 2 **watchers** (website and MSSQL) and has set a lot of useful hooks is presented below:
```csharp
var sentryConfiguration = SentryConfiguration
    .Create()
    .SetHooks(hooks =>
    {
        hooks.OnError(exception => Logger.Error(exception));
        hooks.OnIterationCompleted(iteration => OnIterationCompleted(iteration));
    })
    .AddWatcher(mssqlWatcher)
    .AddWatcher(websiteWatcher, hooks =>
    {
        hooks.OnStartAsync(check => WebsiteHookOnStartAsync(check));
        hooks.OnFailureAsync(result => WebsiteHookOnFailureAsync(result));
        hooks.OnSuccessAsync(result => WebsiteHookOnSuccessAsync(result));
        hooks.OnCompletedAsync(result => WebsiteHookOnCompletedAsync(result));
    })
    .SetGlobalWatcherHooks(hooks =>
    {
        hooks.OnStart(check => GlobalHookOnStart(check));
        hooks.OnFailure(result => GlobalHookOnFailure(result));
        hooks.OnSuccess(result => GlobalHookOnSuccess(result));
        hooks.OnCompleted(result => GlobalHookOnCompleted(result));
        hooks.OnError(exception => Logger.Error(exception));
    })
    .SetIterationsCount(100)
    .SetIterationDelay(TimeSpan.FromMinutes(1))
    .Build();   
```
The **Sentry** (the same like the watchers) can be also configured with lambda expression, like this:
```csharp
var sentry = Sentry.Create(cfg =>
{
    cfg.AddWatcher(websiteWatcher)
       .AddWatcher(mssqlWatcher);
});
```
Once the **Sentry** has been configured, just start it, and it will do the rest.
```csharp
await sentry.StartAsync();
```
