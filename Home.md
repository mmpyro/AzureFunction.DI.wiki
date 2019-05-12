# AzureFunction.DI
It's light wrapper for Microsoft.Extensions.DependencyInjection package which allows to use Containers inside AzureFunction.

### Download
**Package Manager**
```
Install-Package AzureFunction.DI -Version 1.0.2
```
**.NET cli**
```
dotnet add package AzureFunction.DI --version 1.0.2
```

### Module
To define your own module class needs to implement IModule interface.
```cs
public interface IModule
{
    void Load(IServiceCollection services);
}

public class SnapshotManagerModule : IModule
{
    public void Load(IServiceCollection services)
    {
        services.AddTransient<IRepositoryFactory, DocumentDbFactory>();
        services.AddSingleton<IMessageProcessor, MessageProcessor>();
        services.AddTransient<IPoisonMessageRepository, PoisonMessageRepository>();
        services.AddTransient<IPolicyRegistry, PolicyRegistry>();
    }
}
```
Objects are registered inside Load method. It's just a IServiceCollection so if you are not familiar with it look some tutorial about DI for dotnet core.
To use module inside azure function, register static container builder field.
```cs
private static readonly IContainerBuilder _containerBuilder = new ContainerBuilder()
    .AddModule(new SnapshotManagerModule());
```

Below example shows how create container builder which is share between all AzureFunction instances and create local instance of container based on it. That approach gives us possibility to register additional instances like config or logger to it.
 
```cs
public static class SnapshotManagerFunc
 {
     private static readonly IContainerBuilder _containerBuilder = new ContainerBuilder()
         .AddModule(new SnapshotManagerModule());


     [FunctionName("SnapshotManager-Polly")]
     public static void Run([EventHubTrigger("vehicles", Connection = "vehicleHubConnectionString", ConsumerGroup = "polly")] EventData[] messages,
         ILogger log, ExecutionContext context)
     {
         var config = new ConfigurationBuilder()
              .SetBasePath(context.FunctionAppDirectory)
              .AddJsonFile("local.settings.json", optional: true, reloadOnChange: true)
              .AddEnvironmentVariables()
              .Build();

         var container = _containerBuilder
             .AddInstance(log)
             .AddInstance(config)
             .Build();

         try
         {
             var messageProcessor = container.Resolve<IMessageProcessor>();
             messageProcessor.ProcessAsync(messages.Select(m => new EventDataWrapper(m)).ToArray());
         }
         catch (Exception ex)
         {
             log.LogError(ex, "Malfunction unable to process data.");
         }
     }
 }
```

Of course you might build static container if registering object during AzureFunction is not case.
```cs
private static readonly IContainer _containerBuilder = new ContainerBuilder()
            .AddModule(new EventManagerModule()).Build();
```

### ContainerBuilder
ContainerBuilder allows for adding modules, transcient, scoped, singleton and class instances from which containers is builded.

```cs
private static readonly IContainer _containerBuilder = new ContainerBuilder()
    .AddSingleton<IMessageProcessor, MessageProcessor>()
    .AddTranscient<IPoisonMessageRepository, PoisonMessageRepository>()
    .AddInstance(new ConsoleLogger())
    .AddModule(new CommonModule())
    .AddModule(new EventManagerModule()).Build();
```

### Resolve
To resolve registered object invoke Resolve method on container instance. 
```cs
var messageProcessor = container.Resolve<IMessageProcessor>();
```