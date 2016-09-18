Logging messages (hooks invocation, watcher checks, errors etc.) is a feature available thanks to the **IWardenLogger** interface:
```csharp
public interface IWardenLogger
{
    void Trace(string message);
    void Info(string message);
    void Error(string message, Exception exception = null);
}
```
 - **Trace** - logs the message using the _Trace_ log level.
 - **Info** - - logs the message using the _Info_ log level.
 - **Error** - - logs the error message and optional exception using the _Error_ log level.

The log level simply defines which messages should be written to the output:

```csharp
public enum WardenLoggerLevel
{
    Error = 1,
    Info = 2,
    Trace = 3,
    All = 4
}
```

### Configuration:

**Logger** can be configured using the _SetLogger()_ method available while configuring either the **[Warden](https://github.com/warden-stack/Warden/wiki/Warden)** or **[Warden Manager](https://github.com/warden-stack/Warden/wiki/Warden-Manager)**. 

```csharp
SetLogger(() => new MyLogger());
```

It is also possible to use the built-in _Console Logger_:
```csharp
WithConsoleLogger(minLevel: WardenLoggerLevel.Info, useColors: true);
```
