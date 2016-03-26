**MsSqlWatcher** can be used either for simple database monitoring (e.g. checking if a connection can be made) or more advanced one which may include running a specialized query.

### Configuration:

 - **WithQuery()** - executes the specified query on a selected database.
 - **WithTimeout()** - timeout after which the invalid result will be returned.
 - **EnsureThat()** - predicate containing a received query result of type *IEnumerable<dynamic>* that has to be met in order to return a valid result.
 - **EnsureThatAsync()** - async  - predicate containing a received query result of type *IEnumerable<dynamic>* that has to be met in order to return a valid result
 - **WithConnectionProvider()** - provide a  custom *IDbConnection* which is responsible for making a connection to the database.
 - **WithMsSqlServiceProvider()** - provide a  custom *IMsSql* which is responsible for executing a query on a database based on the *IDbConnection*.

**MsSqlWatcher** can be configured by using the **MsSqlWatcherWatcherConfiguration** class or via the lambda expression passed in a specialized constructor.

Example of an MSSQL monitoring.
```csharp
var configuration = MsSqlWatcherConfiguration
    .Create(@"Data Source=.\sqlexpress;Initial Catalog=MyDatabase;Integrated Security=True")
    .WithQuery("select * from users where id = @id", new Dictionary<string, object> {["id"] = 1 })
    .EnsureThat(users => users.Any(user => user.Name == "admin"))
    .Build();
var mssqlWatcher = MsSqlWatcher.Create("My database watcher", configuration);
```