> Define "health checks" for your applications, resources and infrastructure. Keep your Warden on the watch.


**Warden** uses the fluent configuration API to define a set of **[watchers](https://github.com/spetz/Warden/wiki/watcher)** that are responsible for performing a check (monitoring) on the selected resources. On top of that you may use the **[integrations](https://github.com/spetz/Warden/wiki/integration)** to connect to the external services and for example easily send an email.
 
**Warden** can be used in any .NET application (Console, WPF, Web etc.), however, the most typical example would probably be some kind of background service (e.g. Windows Service) that works all the time, therefore, is able to monitor 24/7 the defined resources. 

The main purpose of the **Warden** is to provide an easy, yet customizable way to quickly build a service that will be responsible for monitoring your system and infrastructure.** It's simple and lightweight library, but powerful enough to handle the most common scenarios such as notifying about failures, exceptions, successful checks and more. On top of that, you can build your custom metrics using the specialized types of responses returned by each watcher, and make use of that data to store and visualize e.g. the uptime and downtime of your system. 

**Warden** makes use of the asynchronous methods. It does not possess any external reference or dependency. Each watcher is an independent package that can be easily configured and plugged in and is built on top of the common _**IWatcher**_ interface that exposes a single method. It's quite easy to build a custom watcher if you feel a need to attach your own specific logic for some resource. 

To start with, first, take a look at the **[watchers](https://github.com/spetz/warden/wiki/Watcher)**, next learn more about the **[hooks](https://github.com/spetz/Warden/wiki/Hooks)** and **[integrations](https://github.com/spetz/Warden/wiki/integration)** and finally proceed to the **[Warden](https://github.com/spetz/Warden/wiki/Warden)** itself.


### Installation:

Available as a **[NuGet package](https://www.nuget.org/packages/Warden/)**. 
```
Install-Package Warden -Pre
```

**Watchers** and **integrations** are available as a separate _NuGet packages_ listed **[here](https://www.nuget.org/profiles/Spetz)**.

### Examples

Please browse the **[source code](https://github.com/spetz/warden/tree/master/src)**, examples can be found under the _Warden.Examples_ namespace, such as the _Warden.Examples.Console_ or _Warden.Examples.WindowsService_. 