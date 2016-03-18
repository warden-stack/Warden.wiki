Sentry instance is responsible for executing all of the configured watchers in a single iteration, that are part of a repeatable loop(infinite by default, but it can be configured - both the interval which is 5 seconds by default, and the total number of iterations).
It can be configured to accept the hooks (callbacks) both for Sentry and watchers events (such as completed iteration or when the particular watcher returns an error). The example configuration that makes use of 2 watchers (website and MSSQL) and has set a lot of useful hooks is presented below:
```csharp

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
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