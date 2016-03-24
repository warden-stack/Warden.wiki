**Hooks** are basically a callbacks that are being invoked by the specific actions, both by the **[Sentry](https://github.com/spetz/Sentry/wiki/Sentry)** and the **[Watchers](https://github.com/spetz/Sentry/wiki/Watchers)**.
By using the **hooks** you are able to collect a lot of informative data and get instantly nofitied e.g. when an error occurs, so that you may for example notify the system administrator that some particular resource has just become unavailable or collect the custom metrics. 

Below is the list of **hooks** available for the watchers:

 * **OnStart()** - invoked when the *ExecuteAsync()* is about to start. 
 * **OnStartAsync()** - invoked when the *ExecuteAsync()* is about to start. 
 * **OnSuccess()** - invoked when the *ExecuteAsync()* succeeded.
 * **OnSuccessAsync()** - invoked when the *ExecuteAsync()* succeeded.
 * **OnFirstSuccess()**- invoked when the *ExecuteAsync()* succeeded for the first time after the previous check didn't succeed.
 * **OnFirstSuccessAsync()**- invoked when the *ExecuteAsync()* succeeded for the first time after the previous check didn't succeed.
 * **OnFailure()** - invoked when the *ExecuteAsync()* failed.
 * **OnFailureAsync()**- invoked when the *ExecuteAsync()* failed.
 * **OnFirstFailure()** - invoked when the *ExecuteAsync()* failed for the first time after the previous check did succeed.
 * **OnFirstFailureAsync()**- invoked when the *ExecuteAsync()* failed for the first time after the previous check did succeed.
 * **OnCompleted()** - invoked when the *ExecuteAsync()* completed, regardless it's succeeded or not.
 * **OnCompletedAsync()**- invoked when the *ExecuteAsync()* completed, regardless it's succeeded or not.
 * **OnError()** - invoked when the *ExecuteAsync()* threw an exception.
 * **OnErrorAsync()**- invoked when the *ExecuteAsync()* threw an exception.
 * **OnFirstError()** - invoked when the *ExecuteAsync()* threw an exception for the first time after the previous check either succeeded or not.
 * **OnFirstErrorAsync()** - invoked when the *ExecuteAsync()* threw an exception for the first time after the previous check either succeeded or not.

Configuring hooks for the watchers can be done in two ways - **you can set the custom hooks for the specific watcher and/or the global, default hooks that will be common for all of the watchers**. Please note that if you specify both, the global hooks and custom hooks e.g. OnStart() common for all of the watchers, and OnStart() as a separate configuration for a specific watcher, this particular watcher will have two OnStart() hooks defined that will be invoked respectively.

Configuring the watcher hooks is done via the SentryConfiguration:

```csharp
var configuration = SentryConfiguration
    .Create()
    .AddWatcher(apiWatcher)
    .AddWatcher(mssqlWatcher)
    .AddWatcher(mongoDbWatcher)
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
    .Build();
```
In the example above, the website watcher will have it's own specific hooks, but also will inherit the common hooks configured with the *SetGlobalWatcherHooks()*.