More info will be posted soon.

```csharp
var configuration = MongoDbWatcherConfiguration
    .Create("MyDatabase", "mongodb://localhost:27017", timeout: TimeSpan.FromSeconds(3))
    .WithQuery("Users", "{\"name\": \"admin\"}")
    .EnsureThat(users => users.Any(user => user.role == "admin"))
    .Build();
var mongoDbWatcher = MongoDbWatcher.Create("My MongoDB watcher", configuration);
```
