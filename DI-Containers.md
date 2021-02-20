Page version: **3.x** / [2.x](DI-Containers-(v2.x))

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

LightBDD offers support for DI containers, simplifying dependencies management between scenario and step contexts.
The main scenario for DI is to resolve context instances for the [contextual scenarios](Scenario-Steps-Definition#contextual-scenarios) and [contextual composite steps](Composite-Steps-Definition), however, it is also possible to use DI in standard scenarios.

By default, LightBDD uses a custom implementation of DI container (that does not require any package dependencies), however, it may offer less features than well-known DI implementations.
 
## How does DI work in LightBDD

LightBDD uses the hierarchical (scoped) container approach.

From LightBDD 3.3.0, the following Lifetime Scopes are used by the LightBDD engine:
* `LifetimeScope.Global` - container root scope covering all tests,
* `LifetimeScope.Scenario` - scenario scope covering single scenario,
* `LifetimeScope.Local` - local scope covering given composite step, where it is possible to have multiple nested local scopes if nested composite steps are used.

### Root container

The root container is configured and instantiated during LightBDD configuration.  
Its lifetime covers the execution of all scenarios.  
It is disposed after LightBDD finishes execution of all scenarios, after report generation.  

The root container holds all singleton instances of the dependencies that should be shared within all tests.

The implementations of DI containers should associate `LifetimeScope.Global` with the root container.

### Container scopes

The container scopes are hierarchical and LightBDD leverages them to control the lifetime of the dependencies resolved for scenarios or composite steps.

During DI configuration it is possible to specify the instantiation strategy and instance shareability within given scopes and between nested scopes, where the possible configuration options depend on the chosen DI implementation.

#### Scenarios

For every scenario, a new container scope is instantiated, which is then used to resolve any dependencies needed by the scenario. The lifetime of that scope matches the scenario execution period, where any new instances resolved within the scope have a chance to be disposed after scenario finish (depending on the configuration and container implementation).

Since LightBDD 3.3.0, the engine initiates the scenario scope with `LifetimeScope.Scenario` parameter, allowing DI implementations to handle the scenario-specific dependency registrations.

#### Composite steps

Similarly to scenarios, a new container scope is also created for every [composite step](Composite-Steps-Definition) - no matter if it was created with custom context (`WithContext<T>()`) or not.

Since LightBDD 3.3.0, the engine initiates composite step scopes with `LifetimeScope.Local` parameter.

_Please note that for nested composite steps, every composite step is executed within its own container scope._

## Configuring DI container

The DI container can be configured during [LightBDD configuration](LightBDD-Configuration) with the following code:
```c#
protected override void OnConfigure(LightBddConfiguration configuration)
{
    configuration.DependencyContainerConfiguration()
        .UseXXX(); //choose your container and configure it
}
```

...where `UseXXX()` method represents chosen DI implementation.

**Please note** that the DI configuration is an optional step. If no explicit configuration is made, the [default DI container](#default-di-container) will be used by LightBDD.

Please check [DI implementations](#di-implementations) section to learn how to integrate with specific DI implementations.

# DI usage

## Using DI containers in contextual scenarios

The contextual scenarios and composite steps are the places where DI can be used in the most seamless way.

The parameter-less versions of `WithContext<T>()` methods use DI to instantiate the `T` context and are capable of instantiating context having parameterized constructors.

Let's look at the following code:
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

Since LightBDD 3.3.0, it is possible to configure the context after its instantiation and provide the scenario or composite step-specific data.

For contexts requiring customization on the constructor level, it is possible to write:

```c#
Runner
  .WithContext(resolver => new MyContext(_dependency1, resolver.Resolve<MyDependency2>()))
```
or
```c#
CompositeStep
  .DefineNew()
  .WithContext(resolver => new MyContext(_dependency1, resolver.Resolve<MyDependency2>()))
```

For contexts requiring additional setup after instantiation, it is possible to write:
```c#
Runner
  .WithContext<MyContext>(context => context.UserId = _scenarioUserId)
```
or
```c#
CompositeStep
  .DefineNew()
  .WithContext<MyContext>(context => context.UserId = _scenarioUserId)
```

Finally, it is possible to mix both methods:

```c#
Runner
  .WithContext(
    resolver => new MyContext(_dependency1, resolver.Resolve<MyDependency2>()),
    context => context.UserId = _scenarioUserId)
```
or
```c#
CompositeStep
  .DefineNew()
  .WithContext(
    resolver => new MyContext(_dependency1, resolver.Resolve<MyDependency2>()),
    context => context.UserId = _scenarioUserId)
```

## Programmatic access to DI container

In the situations where there is no explicit scenario/step context, it is still possible to use DI to resolve some dependencies programmatically within any **step method**:
```c#
public class My_feature: FeatureFixture
{
  private ApiClient _apiClient;

  private void Given_an_api_client()
  {
    _apiClient = StepExecution.Current.GetScenarioDependencyResolver().Resolve<ApiClient>();
  }
}
```

Please note that this method will fail with an exception if used outside of the step method.

Please note also that this method will always return the scenario-scope resolver object, even if called from the composite step.

To access `Resolve<>()` method, please add `using LightBDD.Core.Dependencies;`.

## Access to DI container from decorators

The DI dependency resolver is accessible also from the scenario and step decorators:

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

Please note that unlike `StepExecution.Current.GetScenarioDependencyResolver()`, the `DependencyResolver` property of step decorator will return a current scope resolver (so will work properly for composite steps).

# DI implementations

## Default DI container

The default DI container (called also `BasicDependencyContainer`) is used by LightBDD if no DI is configured.

It offers the following features:
* allows resolving types (classes and structures) with 1 public constructor,
* supports constructor dependency injections,
* supports singleton registrations, 
* supports disposing dependencies upon its disposal, if dependency implements `IDisposable` interface,
* supports container scopes.

To use `BasicDependencyContainer` no additional configuration, nor explicit types registration is needed. Upon type resolution, it will analyze its constructor and try to resolve all dependencies by either:
* returning the registered singleton instance (if configured),
* instantiating the dependency using its constructor.

Please note that `BasicDependencyContainer` only operates on concrete types, so it does not support automatic instantiation of interfaces or abstract classes unless they are explicitly registered.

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

Please note that `RegistrationOptions` allows customizing the registration, where:
* `new RegistrationOptions()` means registering type as self, where DI should dispose it if it implements `IDisposable` interface,
* `.ExternallyOwned()` means that type should never be disposed by DI,
* `.As<T>()` allows to register the type as a base class or interface.

## LightBDD.Autofac

For the scenarios where more advanced DI is needed, it is possible to install the `LightBDD.Autofac` package and use `Autofac` DI.

To install the `Autofac` DI, one of the following code is needed:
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

LightBDD supports also integration with any DI container that is compatible with `Microsoft.Extensions.DependencyInjection.Abstractions` and implements `IServiceProvider` interface.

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

The `ResourcePool<T>` class fits well in this scenario. It allows creating a pool of such objects that will be lent for the scenario execution (via `ResourceHandle<T>`) and given back after the test is done.

### ResourcePool
The `ResourcePool<T>` can be initialized in 2 ways:
* `ResourcePool(TResource[] resources, bool takeOwnership = true)` creates the pool with a pre-set array of resources, where `takeOwnership` flag specifies if the pool is responsible for disposing the resources,
* `ResourcePool(Func<TResource> resourceFactory, int limit = int.MaxValue)` creates the pool with resource factory function being able to instantiate new resource and `limit` parameter specifying a maximum number of resources that can be managed by the pool. In this mode, the pool will start with no resources, where the resources will be instantiated on request, up to the specified limit.

### ResourceHandle

To use the `ResourcePool<T>`, a handle has to be created by one of the following method:
* `ResourceHandle<TResource> handle = pool.CreateHandle();`
* `ResourceHandle<TResource> handle = new ResourceHandle(pool);`

The `ResourceHandle<T>` allows obtaining the resource from the pool via `Task<TResource> ObtainAsync()` method, where the resource is being obtained during the first call to `ObtainAsync()` while subsequent calls return the same instance of the resource.

The `ObtainAsync()` method works in the following way:
* returns the resource, if handle already have it obtained via the previous call to `ObtainAsync()`, otherwise
* if resource pool has free resources, it obtains the first one, taking it off the pool, otherwise
* if resource pool has a method to create a resource and the limit has not been reached yet, it obtains it by requesting a new resource to be created, otherwise
* it will await until any resource gets returned to the pool or until timeout (if specified).

*Note:* There is a `Task<TResource> ObtainAsync(CancellationToken token)` overload, allowing to specify the cancellation token.

The obtained resource is returned to the pool upon handle disposal (done manually or by DI).

### ResourcePool example usage

The sample registration code is here:
```c#
public class ConfiguredLightBddScopeAttribute : LightBddScopeAttribute
{
    protected override void OnConfigure(LightBddConfiguration configuration)
    {
        configuration.DependencyContainerConfiguration()
            .UseDefaultContainer(ConfigureContainer);
    }

    private void ConfigureContainer(ContainerConfigurator config)
    {
        config.RegisterInstance(
            new ResourcePool<ChromeDriver>(CreateDriver),
            new RegistrationOptions());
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

    // Injected by DI container
    public HtmlReportContext(ResourceHandle<ChromeDriver> driverHandle)
    {
        _driverHandle = driverHandle;
    }

    public async Task Given_page_is_open()
    {
        // this obtains the resource from the pool
        Driver = await _driverHandle.ObtainAsync();

        Driver.Navigate().GoToUrl( /* ... */);
    }
}
```

_Continue reading: [Formatting Parameterized Steps](Formatting-Parameterized-Steps)_