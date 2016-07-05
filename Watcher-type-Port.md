**PortWatcher** can be used for port monitoring.

### Installation:

Available as a **[NuGet package](https://www.nuget.org/packages/Warden.Watchers.Port)**. 
```
Install-Package Warden.Watchers.Port
```

### Configuration:

- **WithTimeout()** - timeout after which the invalid result will be returned.
 - **EnsureThat()** - predicate containing a received *IHttpResponse* that has to be met in order to return a valid result.
 - **EnsureThatAsync()** - async predicate containing a received *IHttpResponse* that has to be met in order to return a valid result.
- **WithDnsResolver()** - provide a  custom *IDnsResolver* which is responsible for resolving the DNS. 
- **WithTcpClientProvider()** - provide a  custom *ITcpClient* which is responsible for handling the TCP connection.
 

**PortWatcher** can be configured by using the **PortWatcherConfiguration** class or via the lambda expression passed to a specialized constructor.

Example of configuring the watcher via provided configuration class:
```csharp
var configuration = PortWatcherConfiguration
    .Create("www.google.com", 80)
    .Build();
var portWatcher = PortWatcher.Create("Port watcher", configuration);

var wardenConfiguration = WardenConfiguration
    .Create()
    .AddWatcher(portWatcher)
    //Configure other watchers, hooks etc.
```

Example of adding the watcher directly to the **Warden** via one of the extension methods:
```csharp
var wardenConfiguration = WardenConfiguration
    .Create()
    .AddPortWatcher("www.google.com", 80)
    //Configure other watchers, hooks etc.
```

Please note that you may either use the lambda expression for configuring the watcher or pass the configuration instance directly. You may also configure the **hooks** by using another lambda expression available in the extension methods.

### Check result type:
**PortWatcher** provides a custom **PortWatcherCheckResult** type which contains additional values.

```csharp
public class PortWatcherCheckResult: WatcherCheckResult
{
    public string Hostname { get; }
    public int Port { get; }
}
```
### Custom interfaces:
```csharp
public interface IDnsResolver
{
    IPAddress GetIpAddress(string hostnameOrIp);
}

public interface ITcpClient
{
    bool IsConnected { get; }
    Task ConnectAsync(IPAddress ipAddress, int port, TimeSpan? timeout = null);
}
```

**IDnsResolver** is responsible for resolving the DNS. It can be configured via the *WithDnsResolver()* method. 
**ITcpClient** is responsible for handling the TCP connection. It can be configured via the *WithTcpClientProvider()* method. By default it is based on the **[System.Net.Sockets.TcpClient](https://msdn.microsoft.com/en-us/library/system.net.sockets.tcpclient(v=vs.110).aspx)**.