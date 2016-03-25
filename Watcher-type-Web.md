**WebWatcher** can be used either for simple website monitoring, or more advanced API monitoring. More info will be posted soon.

Example of a website monitoring.
```csharp
var configuration = WebWatcherConfiguration
    .Create("http://httpstat.us/200")
    .Build();

var websiteWatcher = WebWatcher.Create("Website watcher", configuration);
```

Example of an API monitoring.
```csharp
var configuration = WebWatcherConfiguration
    .Create("http://my-api.com", HttpRequest.Post("users", new {name = "test"},
        headers: new Dictionary<string, string>
        {
            ["Authorization"] = "Token MyBase64EncodedString",
        }))
    .EnsureThat(response => response.Headers.Any())
    .Build();

var apiWatcher = WebWatcher.Create("API watcher", configuration );
```