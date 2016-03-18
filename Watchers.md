**Watcher** is responsible for performing the check on the given resource (e.g. API or database). There are many different watchers such as: MSSQL, MongoDB, API, website; and each one of them does implement the same interface:
```csharp
public interface IWatcher
{
    string Name { get; }
    Task<IWatcherCheckResult> ExecuteAsync();
}
```
You can name it whatever you'd like. The invocation of the **_ExecuteAsync()_** method results in a single check on a selected resource (for example it may send the POST request to the API or run a SQL query on a database). All of the watchers are configurable (each watcher has its specific configuration) and all of them are a part of the Sentry that executes watcher checks in iterations (a single cycle that runs all of the configured watchers). 
Here's the example configuration of the webiste, MSSQL and website watchers:
```csharp
var websiteWatcherConfiguration = WebsiteWatcherConfiguration
    .Create("http://mywebsite.com")
    .EnsureThat(response => response.Headers.Location != null)
    .Build();
var websiteWatcher = WebsiteWatcher.Create("My website watcher", websiteWatcherConfiguration);
 
var mssqlWatcherConfiguration = MsSqlWatcherConfiguration
    .Create(ConfigurationManager.ConnectionStrings["MyDatabase"].ConnectionString)
    .WithQuery("select * from users where id = @id", new Dictionary<string, object> {["id"] = 1 })
    .EnsureThat(users => users.Any(user => user.Name == "admin"))
    .Build();
var mssqlWatcher = MsSqlWatcher.Create("My database watcher", mssqlWatcherConfiguration);
```

