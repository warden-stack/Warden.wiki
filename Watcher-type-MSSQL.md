More info will be posted soon.

```csharp
var configuration = MsSqlWatcherConfiguration
    .Create(ConfigurationManager.ConnectionStrings["MyDatabase"].ConnectionString)
    .WithQuery("select * from users where id = @id", new Dictionary<string, object> {["id"] = 1 })
    .EnsureThat(users => users.Any(user => user.Name == "admin"))
    .Build();
var mssqlWatcher = MsSqlWatcher.Create("My database watcher", configuration);
```
