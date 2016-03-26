**WebWatcher** can be used either for simple website monitoring or more advanced API monitoring. 

### Configuration:

 - **WithRequest()** - sets the specific *IHttpRequest* type (GET, POST, PUT, DELETE), can be also configured via constructor.
 - **WithTimeout()** - timeout after which the invalid result will be returned.
 - **EnsureThat()** - predicate containing a received *IHttpResponse* that has to be met in order to return a valid result.
 - **EnsureThatAsync()** - async predicate containing a received *IHttpResponse* that has to be met in order to return a valid result.
 - **SkipStatusCodeValidation()** - return a valid result even if the *HttpStatusCode* is not valid (e.g. 400 Bad Request).
 - **WithHttpServiceProvider()** - provide a  custom *IHttpService* which is responsible for making a request (HttpClient is being used by default).

**WebWatcher** can be configured by using the **WebWatcherConfiguration** class or via the lambda expression passed in a specialized constructor.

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

### Custom interfaces:
```csharp
public interface IHttpService
{
    Task<IHttpResponse> ExecuteAsync(string baseUrl, IHttpRequest request, TimeSpan? timeout = null);
}
```

**IHttpService** is responsible for making an HTTP request. It can be configured via the *WithHttpServiceProvider()* method. By default it is based on the HttpClient.