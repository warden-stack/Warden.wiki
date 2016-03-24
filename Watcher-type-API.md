More info will be posted soon.

```csharp
var configuration = ApiWatcherConfiguration
    .Create("http://my-api.com", HttpRequest.Post("users", new {name = "test"}))
    .WithHeaders(new Dictionary<string, string>
    {
        ["Authorization"] = "Token MyBase64EncodedString",
    })
    .EnsureThat(response => response.Headers.Location != null)
    .Build();
```
