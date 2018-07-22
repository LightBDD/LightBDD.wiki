* [DI containers support](#di-containers-support)
  * [How does DI work in LightBDD](#how-does-di-work-in-lightbdd)
  * [Configuring DI container](#configuring-di-container)
* [DI usage](#di-usage)
  * [Using DI containers in contextual scenarios](#using-di-containers-in-contextual-scenarios)
  * [Programmatic access to DI container](#programmatic-access-to-di-container)
  * [Access to DI container from decorators](#access-to-di-container-from-decorators)
* [DI implementations](#di-implementations)
  * [Default DI container](#default-di-container)
  * [LightBDD.Autofac](#lightbddautofac)
  * [LightBDD.Extensions.DependencyInjection](#lightbddextensionsdependencyinjection)
* [Support classes](#support-classes)
  * [ResourcePool and ResourceHandle](#resourcepool-and-resourcehandle)

# DI containers support

Since version 2.4.0 it is possible now to use DI containers with LightBDD. 

The main scenario for DI is to resolve context instances for the [contextual scenarios](Scenario-Steps-Definition#contextual-scenarios) and [contextual composite steps](Composite-Steps-Definition), however it is also possible to use DI in standard scenarios.

By default, LightBDD uses a very basic implementation of DI container (that does not require any package dependencies), however it offers also few integrations with mature DI implementations.
 
## How does DI work in LightBDD

LightBDD uses the hierarchical (scoped) container approach.

### Root container

The root container is configured and instantiated during LightBDD configuration. This is the time when any singleton instances are configured in the container.

The root container is disposed after LightBDD finish execution of all scenarios, after report generation.

### Container scopes

For every scenario, a new container scope is instantiated, that is later used to resolve any dependencies needed by the scenario. The lifespan of that scope is the scenario, where any new instances resolved within the scope will have a chance to be disposed after scenario finish (depending on the configuration and container implementation).

Similarly to scenarios, a new container scope is also created for every [composite step](Composite-Steps-Definition) (no matter if it uses own context or not).

When scope is created, it is shared between all steps belonging to the scenario or composite step.

Finally, container scopes are hierarchical, which means that they are aware of their parent and depending on configuration can use dependencies specified in higher scopes for injections.

## Configuring DI container

The DI container can be configured during LightBDD configuration with following code:
```c#
protected override void OnConfigure(LightBddConfiguration configuration)
{
    configuration.DependencyContainerConfiguration()
        .UseXXX(); //choose your container and configure it
}
```

...where `UseXXX()` method represents chosen DI implementation.

**Please note** that the DI configuration is an optional step. If no explicit configuration is made, the [default DI container](#default-di-container) will be used by LightBDD, offering some basic DI capability.

Please check [DI implementations](#di-implementations) section to learn how to integrate with specific DI implementations.

# DI usage

## Using DI containers in contextual scenarios

The contextual scenarios and composite steps are the places where DI can be used in most seamless way.

Since version 2.4.0 the `WithContext<T>()` parameter-less methods has been modified to use DI to instantiate the `T` context and now they are capable of instantiating context having parameterized constructors.

Let's look at following code:
```c#
public class MyContext
{
  public MyContext(MyDependency1 dependency1, MyDependency2 dependency2) { /* ... */ }
}

public class My_feature: FeatureFixture
{
  public void My_scenario()
  {
    Runner
      .WithContext<MyContext>() //use DI
      .RunScenario( /* ... */ );
  }

  private CompositeStep Given_customer_is_logged_in()
  {
    return CompositeStep
      .DefineNew()
      .WithContext<MyContext>() //use DI
      .AddSteps( /* ... */ )
      .Build();
  }
}
```

In both cases, the `.WithContext<MyContext>()` will use DI to resolve `MyContext` and it's dependencies.

## Programmatic access to DI container

In the situations where there is no explicit scenario/step context, it is still possible to use DI to resolve some dependencies programmatically within any **step method**:
```c#
public class My_feature: FeatureFixture
{
  private ApiClient _apiClient;

  private void Given_an_api_client()
  {
    _apiClient = StepExecution.GetScenarioDependencyResolver().Resolve<ApiClient>();
  }
}
```

Please note that this method will fail with exception if used outside of the step method.

Please note also that this method will always return the scenario-scope resolver object, even if called from composite step.

## Access to DI container from decorators

Since version 2.4.0, it is possible also to access DI dependency resolver from the scenario and step decorators:

```c#
class MyScenarioDecorator : IScenarioDecorator
{
    public async Task ExecuteAsync(IScenario scenario, Func<Task> scenarioInvocation)
    {
        var dependency = scenario.DependencyResolver.Resolve<MyDependency>();
        /* ... */
    }
}

class MyStepDecorator : IStepDecorator
{
    public async Task ExecuteAsync(IStep step, Func<Task> stepInvocation)
    {
        var dependency = step.DependencyResolver.Resolve<MyDependency>();
        /* ... */
    }
}
```

Please note that unlike `StepExecution.GetScenarioDependencyResolver()`, the `DependencyResolver` property of step decorator will return a current scope resolver (so will work properly for composite steps).

# DI implementations

## Default DI container

The default DI container (called also `BasicDependencyContainer`) is used by LightBDD if no DI is configured.

It offers following features:
* allows to resolve types (classes and structures) with 1 public constructor,
* supports constructor dependency injections,
* supports singleton registrations, 
* supports disposal of dependencies upon disposal, if dependency implements IDisposable interface,
* supports container scopes.

To use `BasicDependencyContainer` no additional configuration, nor explicit types registration is needed. Upon type resolution, it will analyze it's constructor and try to resolve all dependencies by either:
* returning the registered singleton instance (if configured),
* instantiating the dependency using it's constructor.

Please note that `BasicDependencyContainer` only operates on concrete types, so it does not support automatic instantiation of interfaces or abstract classes, unless they are explicitly registered.

To register singletons in `BasicDependencyContainer` a following code is needed:

```c#
protected override void OnConfigure(LightBddConfiguration configuration)
{
  configuration.DependencyContainerConfiguration()
    .UseDefaultContainer(cfg => 
    {
       cfg.RegisterInstance(new MySingleton(), new RegistrationOptions());
       cfg.RegisterInstance(new MyOtherSingleton(), new RegistrationOptions().ExternallyOwned().As<IOtherSingleton>().As<ISomethigElse>());
    });
}
```

Please note that `RegistrationOptions` allows to customize the registration, where:
* `new RegistrationOptions()` means registering type as self, where DI should dispose it if it implements `IDisposable` interface,
* `.ExternallyOwned()` means that type should never be disposed by DI,
* `.As<T>()` allows to register the type as base class or interface.

## LightBDD.Autofac

For the scenarios where more advanced DI is needed, it is possible to install the `LightBDD.Autofac` package and use `Autofac` DI.

To install the `Autofac` DI, one of following code is needed:
```c#
protected override void OnConfigure(LightBddConfiguration configuration)
{
  var builder = new ContainerBuilder();
  builder.Register...();
  var container = builder.Build()

  configuration.DependencyContainerConfiguration()
    .UseAutofac(container);
}

// OR

protected override void OnConfigure(LightBddConfiguration configuration)
{
  configuration.DependencyContainerConfiguration()
    .UseAutofac(ConfigureContainer);
}

ContainerBuilder ConfigureContainer()
{
  var builder = new ContainerBuilder();
  builder.Register...();
  return builder;
}
```

## LightBDD.Extensions.DependencyInjection

Since version 2.4.1, it is possible also to use any DI container that is compatible with `Microsoft.Extensions.DependencyInjection.Abstractions` and implements `IServiceProvider` interface.

To do this, the `LightBDD.Extensions.DependencyInjection` package has to be installed.

The following code shows how to integrate with Microsoft DI from `Microsoft.Extensions.DependencyInjection` package:

```c#
protected override void OnConfigure(LightBddConfiguration configuration)
{
  var serviceCollection = new ServiceCollection();
  serviceCollection.Add...();

  configuration.DependencyContainerConfiguration()
    .UseContainer(serviceCollection.BuildServiceProvider());
}
```

# Support classes
## ResourcePool and ResourceHandle

There are scenarios where some heavy dependencies have to be used (such as selenium drivers). Their characteristic is that they can be used by 1 test at a time and they are very costly to create.

The `ResourcePool<T>` class fits well to this scenario. It allows to create a pool of such objects that will be lent for the scenario execution (via `ResourceHandle<T>`), and given back after the test is done.

### ResourcePool
The `ResourcePool<T>` can be initialized in 2 ways:
* `ResourcePool(TResource[] resources, bool takeOwnership = true)` creates the pool with pre-set array of resources, where `takeOwnership` flag specifies if pool is responsible for disposing the resources,
* `ResourcePool(Func<TResource> resourceFactory, int limit = int.MaxValue)` creates the pool with resource factory function being able to instantiate new resource and `limit` parameter specifying maximum number of resources that can be managed by the pool. In this mode, the pool will start with no resources, where the resources will be instantiated on request, up to the specified limit.

### ResourceHandle

To use the `ResourcePool<T>`, a handle has to be created by one of the following method:
* `ResourceHandle<TResource> handle = pool.CreateHandle();`
* `ResourceHandle<TResource> handle = new ResourceHandle(pool);`

The `ResourceHandle<T>` allows to obtain the resource from the pool via `Task<TResource> ObtainAsync()` method, where the resource is being obtained during first call to `ObtainAsync()` while subsequent calls returns the same instance of the resource.

The `ObtainAsync()` method works in following way:
* returns the resource, if handle already have it obtained via previous call to `ObtainAsync()`, otherwise
* if resource pool has free resources, it obtains the first one, taking it off the pool, otherwise
* if resource pool has method to create resource and the limit has not been reached yet, it obtains it by requesting a new resource to be created, otherwise
* it will await until any resource get returned to the pool or until timeout (if specified).

*Note:* There is a `Task<TResource> ObtainAsync(CancellationToken token)` overload, allowing to specify the cancellation token.

The obtained resource is returned back to the pool upon handle disposal (done manually or by DI).

### ResourcePool example usage

The sample registration code is here:
```c#
public class ConfiguredLightBddScopeAttribute : LightBddScopeAttribute
{
    protected override void OnConfigure(LightBddConfiguration configuration)
    {
        configuration.ReportWritersConfiguration()
            .Add(new ReportFileWriter(new PlainTextReportFormatter(), "~" + Path.DirectorySeparatorChar + "Reports" + Path.DirectorySeparatorChar + "FeaturesReport.txt"));

        configuration.DependencyContainerConfiguration().UseDefaultContainer(ConfigureContainer);
    }

    private void ConfigureContainer(ContainerConfigurator config)
    {
        config.RegisterInstance(new ResourcePool<ChromeDriver>(CreateDriver), new RegistrationOptions());
    }

    private ChromeDriver CreateDriver()
    {
        var driver = new ChromeDriver();
        driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromMilliseconds(0);
        return driver;
    }
}
```

... and the sample usage is here:
```c#
// the context is created for each scenario

public class HtmlReportContext
{
    private readonly ResourceHandle<ChromeDriver> _driverHandle;

    public HtmlReportContext(ResourceHandle<ChromeDriver> driverHandle) // Injected by DI container
    {
        _driverHandle = driverHandle;
        HtmlFileName = Path.GetFullPath(BaseDirectory + Path.DirectorySeparatorChar + Guid.NewGuid() + ".html");
        ResultBuilder = new ResultBuilder();
    }

    public async Task When_a_html_report_is_opened()
    {
        Driver = await _driverHandle.ObtainAsync(); // this obtains the resource from the pool
        Driver.Navigate().GoToUrl(HtmlFileName);
        Driver.EnsurePageIsLoaded();
    }
}
```

_Continue reading: [Formatting Parameterized Steps](Formatting-Parameterized-Steps)_