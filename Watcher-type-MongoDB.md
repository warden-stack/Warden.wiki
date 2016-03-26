**MongoDbWatcher** can be used either for simple database monitoring (e.g. checking if a connection can be made) or more advanced one which may include running a specialized query.

### Configuration:

 - **WithQuery()** - executes the specified query on a selected database.
 - **WithTimeout()** - timeout after which the invalid result will be returned.
 - **EnsureThat()** - predicate containing a received query result of type *IEnumerable<dynamic>* that has to be met in order to return a valid result.
 - **EnsureThatAsync()** - async  - predicate containing a received query result of type *IEnumerable<dynamic>* that has to be met in order to return a valid result
 - **WithConnectionProvider()** - provide a  custom *IMongoDbConnection* which is responsible for making a connection to the database. 
 - **WithDatabaseProvider()** - provide a  custom *IMongoDb* which is responsible for executing a query on a database. 

**MongoDbWatcher** can be configured by using the **MongoDbWatcherWatcherConfiguration** class or via the lambda expression passed in a specialized constructor.

Example of an MongoDB monitoring.
```csharp
var configuration = MongoDbWatcherConfiguration
    .Create("MyDatabase", "mongodb://localhost:27017", timeout: TimeSpan.FromSeconds(3))
    .WithQuery("Users", "{\"name\": \"admin\"}")
    .EnsureThat(users => users.Any(user => user.role == "admin"))
    .Build();
var mongoDbWatcher = MongoDbWatcher.Create("My MongoDB watcher", configuration);
```
