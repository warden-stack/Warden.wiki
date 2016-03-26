**Sentry** instance is responsible for invoking it's specifiic hooks and all of the configured **[watchers](https://github.com/spetz/Sentry/wiki/Watchers)** in an **iterations**.  **Iteration** is a single cycle during which all of the ***watchers*** are being executed, defined hooks will be invoked etc.  **Sentry** is defined via the following interface:
```csharp
public interface ISentry
{
    Task StartAsync();
    Task PauseAsync();
    Task StopAsync();
}
```

 - **StartAsync()** - starts the Sentry which includes e.g. running iterations in a loop (infinite by default, but it can be configured - both the interval which is 5 seconds by default, and the total number of iterations).
 - **PauseAsync()** - pauses the Sentry, until it is resumed again by *StartAsync()*. Does not reset the current iteration number (ordinal).
 - **StopAsync()** - stops the Sentry, until it is resumed again by *StartAsync()*. Does reset the current iteration number (ordinal) back to 1.

### Configuration:

**Sentry** can be configured to accept the **hooks** (callbacks) both for the **Sentry** and **watchers** events (such as completed iteration or when the particular **watcher** returns an error). To learn more about hooks, please navigate to the **[hooks](https://github.com/spetz/Sentry/wiki/Hooks)** page. The **SentryConfiguration** exposes the following methods:

 - **AddWatcher()** - add watcher instance that will be executed once the Sentry is runing.
 - **SetHooks()** - configure the hooks specific for the Sentry.
 - **SetGlobalWatcherHooks()** - configure the common hooks specific for the watchers.
 - **SetIterationDelay()** - set the delay between the iterations that is of *TimeSpan* type.
 - **WithoutIterationDelay()** - sets the minimal *TimeSpan* value.
 - **SetIterationsCount()** - if set to the specific number N, it will run only the N number iterations.
 - **RunOnlyOnce()** - run only single iteration.
 - **SetIterationProcessor()** - allows to provide a custom *IIterationProcessor*.
 - **SetCustomDateTimeProvider()** - allows to configure a custom provider for the *DateTime* (UTC by default).

Similiar to the watchers, ***Sentry*** can be configured by passing the ***SentryConfiguration*** instance or using the lambda expression.

The example configuration that makes use of two **watchers** (Web and MSSQL) and has set a lot of the useful hooks is presented below:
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
    .SetIterationDelay(TimeSpan.FromMinutes(1))
    .Build();   
```
And the configuration via the lambda expression may look like this:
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

Please note that the **Sentry** will never throw an exception. In order to get notified about the Sentry specific exceptions, use the *OnError()* hook.

### Iteration processor:
```csharp
public interface IIterationProcessor
{
    Task<ISentryIteration> ExecuteAsync(long ordinal);
}
```

***IIterationProcessor*** is responsible for executing all of the configured watchers and theirs hooks in a cycle called the iteration. It is possible to provide the custom ***IIterationProcessor*** by passing it's instance to the *SetIterationProcessor()* method during the **Sentry** configuration. The ***ISentryIteration*** has been described in the **[hooks](https://github.com/spetz/Sentry/wiki/Hooks)** page at the very bottom under the *Consuming the Sentry hooks data* section.