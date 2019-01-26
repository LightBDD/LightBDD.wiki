Page version: **3.x** / [2.x](Migrating-LightBDD-Versions-(v2.x))

* [Migrating LightBDD 2.x to 3.x](#migrating-lightbdd-1x-to-2x)
  * [Installing LightBDD 3.x](#installinglightbdd-3x)
  * [Migrating LightBDD.NUnit2 to LightBDD.NUnit3](#migrating-lightbddnunit2-to-lightbddnunit3)
  * [Migrating scenario namespaces](#migrating-scenario-namespaces)
  * [Migrating configuration namespaces](#migrating-configuration-namespaces)
  * [Removed namespaces](#removed-namespaces)
  * [Migrating fluent scenarios](#migrating-fluent-scenarios)
  * [Migrating Runner.RunScenarioActionsAsync](#migrating-runnerrunscenarioactionsasync)
* [Uncovered changes](#uncovered-changes)

## Migrating LightBDD 2.x to 3.x

This page describes how to migrate from LightBDD 2.x to 3.x series.
To see example tests projects written in LightBDD 3.x, please browse the [examples](https://github.com/LightBDD/LightBDD/tree/master/examples) directory in the repository.

### Installing LightBDD 3.x

The LightBDD 3.0 is a new major version, which is not binary compatible with LightBDD 2.x. In order to migrate properly, all the packages from previous version have to be updated to 3.0.  
Please note that binding redirection will not work in this case, as LightBDD 3.0 packages are now signed.

To migrate, please either update or uninstall old and install new version of packages:
* LightBDD.Core,
* LightBDD.Framework,
* LightBDD.Autofac,
* LightBDD.Extensions.DependencyInjection,
* LightBDD.NUnit3, LightBDD.XUnit2, LightBDD.MsTest2 or LightBDD.Fixie2.

### Migrating LightBDD.NUnit2 to LightBDD.NUnit3

As LightBDD.NUnit2 is no longer supported by LightBDD 3.x, all projects using it have to be migrated to LightBDD.NUnit3.  
To do that, please:
1. uninstall LightBDD.NUnit2 package,
2. install LightBDD.NUnit3 package,
3. replace `using LightBDD.NUnit2;` to `using LightBDD.NUnit3;` usings.

As LightBDD.NUnit3 was supporting all the features that LightBDD.NUnit2, those steps should be sufficient to migrate LightBDD code.  
To read how to update build scripts to work well with LightBDD.NUnit3, please take a look at the [example project](https://github.com/LightBDD/LightBDD/tree/master/examples/Example.LightBDD.NUnit3).

### Migrating scenario namespaces

With LightBDD 3.x, all scenario extensions are in `LightBDD.Framework.Scenarios` namespace and all of the following usings should be updated to this one:
* `LightBDD.Framework.Scenarios.Basic`,
* `LightBDD.Framework.Scenarios.Extended`,
* `LightBDD.Framework.Scenarios.Compact`,
* `LightBDD.Framework.Scenarios.Contextual`.

_Note: Please note that classes containing scenario methods have been renamed and it is advised to run this migration when all methods are used as extension, i.e. `Runner.RunScenario()` etc._

### Migrating configuration namespaces

With LightBDD 3.x, all the configuration extensions are placed either in `LightBDD.Core.Configuration` or `LightBDD.Framework.Configuration` namespace.
Please read [LightBDD Configuration > Configurable LightBDD features](LightBDD-Configuration#configurable-lightbdd-features) to learn new namespace location of given feature config.

### Removed namespaces

In addition to namespaces mentioned above, a following list of namespaces should be removed:
* `using LightBDD.Framework.Commenting;`,
* `using LightBDD.Framework.Dependencies;`.

### Migrating fluent scenarios

With LightBDD 3.x, the `Runner` offers fluent scenario syntax by default and because of that, there is no more `NewScenario()` method.

All scenarios such as `Runner.NewScenario().AddSteps(...).RunAsync()` should be changed to `Runner.AddSteps(...).RunAsync()`

### Migrating Runner.RunScenarioActionsAsync

With LightBDD 3.x, the `Runner` no longer offers `RunScenarioActionsAsync()` method and scenarios using it should be migrated to fluent syntax.

Before:
```c#

async Task My_scenario()
{
  await Runner.RunScenarioActionsAsync(
    Given_...,
    When_...
    Then_...);
}
```

After:
```c#

async Task My_scenario()
{
  await Runner
    .AddSteps(
        Given_...,
        When_...
        Then_...)
    .RunAsync();
}
```

## Uncovered changes

In case of migration issues please browse [the LightBDD examples code](https://github.com/LightBDD/LightBDD/tree/master/examples) to see how projects looks with LightBDD 3, or ask on [project issues page](https://github.com/LightBDD/LightBDD/issues) for details.
In case of any functionality missing in LightBDD version 3, please feel free to ask on [project issues page](https://github.com/LightBDD/LightBDD/issues).

_Continue reading: [Scenario state management](Scenario-State-Management)_