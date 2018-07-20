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
## Programmatic access to DI container
## Access to DI container from decorators
# DI implementations
## Default DI container
## LightBDD.Autofac
## LightBDD.Extensions.DependencyInjection