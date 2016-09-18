**WardenManager** is an extension that allows controlling the instance of _IWarden_ using the available commands and events. 
It is defined via the following interface:
```csharp
public interface IWardenManager
{
    Task StartAsync();
    Task StopAsync();
}
```

 - **StartAsync()** - start the _Manager_ using the underlying _IWarden_ instance.
 - **PauseAsync()** - stop the _Manager_ including the underlying _IWarden_ instance.

The **WardenManager** can be used for example for the remote controlling of the [Warden](https://github.com/warden-stack/Warden/wiki/Warden) by using the service bus or any other mechanism for sending the commands. 

```csharp
public interface IWardenCommand
{
}

public interface IWardenEvent
{
}
```

The following commands are available:
 - **PauseWarden** - pauses the instance of _IWarden_.
 - **StopWarden** - stops the instance of _IWarden_.
 - **StartWarden** - starts/resumes the instance of _IWarden_.
 - **KillWarden** - kills the process where the instance _IWarden_ is running.
 - **PingWarden** - pings the process where the instance _IWarden_ is running.

And the events:
 - **WardenCommandExecuted** - returned whenever any command is executed, includes the name of the command.
 - **WardenPingResponded** - returned after sending the **PingWarden** command.


### Configuration:

**WardenManager** can be configured to accept the command source and event handler. 

```csharp
public interface IWardenCommandSource
{
    Func<IWardenCommand, Task> CommandReceivedAsync { get; set; }
}
```

The command source is just a callback that needs to be invoked whenever there's a new command available so that **WardenManager** can execute it correctly.

```csharp
public interface IWardenEventHandler
{
    Task HandleAsync<T>(T @event) where T : IWardenEvent;
}
```

The event handler is responsible for pushing out the events from the **WardenManager** so they could be processed e.g. by the external application that controls the Warden remotely.

The example configuration that makes use of the already configured _IWarden_ instance and both _CommandSource_ and _EventHandler_ is presented below. It also uses the [Logger](https://github.com/warden-stack/Warden/wiki/Logger) for the informational purposes.
```csharp
var wardenManager = WardenManager.Create(warden, cfg =>
{
    cfg.SetCommandSource(() => CommandSource)
       .SetEventHandler(() => EventHandler)
       .WithConsoleLogger(minLevel: WardenLoggerLevel.All, useColors: true);
});
```

The complete examples using the _MSMQ_ service bus and the [Rebus](https://github.com/rebus-org/Rebus) library can be found in the solution under the [examples](https://github.com/warden-stack/Warden/tree/master/src/Examples) directory. 
In order to run them, make sure you've enabled the _MSMQ_ and run the _Warden.Examples.CommandsAndEvents.Manager_ application first in order to create a queue that will be used by the _Warden.Examples.CommandsAndEvents.App_.

