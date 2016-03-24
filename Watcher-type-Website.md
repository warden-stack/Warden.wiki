More info will be posted soon.

```csharp
var configuration = WebsiteWatcherConfiguration
    .Create("http://httpstat.us/200")
    .Build();

var websiteWatcher = WebsiteWatcher.Create("My website watcher", configuration);
```

