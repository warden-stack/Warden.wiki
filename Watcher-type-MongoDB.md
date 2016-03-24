More info will be posted soon.

```csharp
var configuration = MongoDbWatcherConfiguration
    .Create("MyDatabase", "mongodb://localhost:27017")
    .EnsureThatAsync(async db =>
    {
        return await db.GetCollection<dynamic>("MyCollection")
            .AsQueryable()
            .AnyAsync(_ => true);
    })
    .Build();
var mongoDbWatcher = MongoDbWatcher.Create("My MongoDB watcher", configuration);
```
