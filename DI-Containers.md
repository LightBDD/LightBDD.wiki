* [DI containers support](#di-containers-support)
  * [How does DI work in LightBDD](#how-does-di-work-in-lightbdd)
  * [Configuring DI container](#configuring-di-container)
* [DI usage](#di-usage)
  * [Using DI containers in contextual scenarios](#using-di-containers-in-contextual-scenarios)
  * [Programmatic access to DI container](#programmatic-access-to-di-container)
* [DI implementations](#di-implementations)
  * [Default DI container](#default-di-container)
  * [LightBDD.Autofac](#lightbddautofac)
  * [LightBDD.Extensions.DependencyInjection](#lightbddextensionsdependencyinjection)

# DI containers support

Since version 2.4.0 it is possible now to use DI containers with LightBDD. 

The main scenario for DI is to resolve context instances for the [contextual scenarios](Scenario-Steps-Definition#contextual-scenarios) and [contextual composite steps](Composite-Steps-Definition), however it is also possible to use DI in standard scenarios.

By default, LightBDD uses a very basic implementation of DI container (that does not require any package dependencies), however it offers also few integrations with mature DI implementations.
 
## How does DI work in LightBDD



## Configuring DI container
# DI usage
## Using DI containers in contextual scenarios
## Programmatic access to DI container
# DI implementations
## Default DI container
## LightBDD.Autofac
## LightBDD.Extensions.DependencyInjection