**Watcher** is responsible for performing the check on the given resource (e.g. API or database). There are many different **watchers** such as: [API](https://github.com/spetz/Sentry/wiki/Watcher-type-API), [MongoDB](https://github.com/spetz/Sentry/wiki/Watcher-type-MongoDB), [MSSQL](https://github.com/spetz/Sentry/wiki/Watcher-type-MSSQL), [website](https://github.com/spetz/Sentry/wiki/Watcher-type-Website); and each one of them does implement the same interface:
```csharp
public interface IWatcher
{
    string Name { get; }
    Task<IWatcherCheckResult> ExecuteAsync();
}
```
You can name it whatever you'd like. The invocation of the **_ExecuteAsync()_** method results in a single check on a selected resource (for example it may send the POST request to the API or run a SQL query on a database). All of the **watchers** are configurable (each **watcher** has its specific configuration) and all of them are a part of the **[Sentry](https://github.com/spetz/Sentry/wiki/Sentry)** that executes **watcher** checks in iterations (a single cycle that runs all of the configured **watchers**). **Watchers** make use of **[hooks](https://github.com/spetz/Sentry/wiki/Hooks)** which provide a lot of the useful information.

Here's the example configuration of the website **watcher**, that will ping the URL _mywebsite.com_ and ensure that the response does include the Location header.
```csharp
var configuration = WebsiteWatcherConfiguration
    .Create("http://mywebsite.com")
    .EnsureThat(response => response.Headers.Location != null)
    .Build();
var websiteWatcher = WebsiteWatcher.Create("My website watcher", configuration);
```

Below is the example configuration of the MSSQL **watcher**, that will run a query on a MSSQL database for the given connection string, and make sure the result of the query returns the user with name = "admin" for the id of 1.
```csharp
var configuration = MsSqlWatcherConfiguration
    .Create(ConfigurationManager.ConnectionStrings["MyDatabase"].ConnectionString)
    .WithQuery("select * from users where id = @id", new Dictionary<string, object> {["id"] = 1 })
    .EnsureThat(users => users.Any(user => user.Name == "admin"))
    .Build();
var mssqlWatcher = MsSqlWatcher.Create("My database watcher", configuration);
```