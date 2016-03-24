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
