Page version: [3.x](Extending-Test-Behavior) / **2.x**

* [Scenario and Step decorators](#scenario-and-step-decorators)
  * [Scenario decorators](#scenario-decorators)
  * [Step decorators](#step-decorators)
* [Exception handling](#exception-handling)
* [Applying decorators](#applying-decorators)
  * [Global level](#global-level)
  * [Class level](#class-level)
  * [Method level](#method-level)

## Scenario and Step decorators

LightBDD offers a facility to decorate scenarios and steps with code extending or altering its behavior.

The decorators can be applied on **scenario** or **step** method in following way:
* as an attribute on the method,
* (since 2.3.6) as an attribute on the class,
* in LightBDD scope config.

The following table shows differences between those cases:

Case | Scope | Execution order
-----|------|-------
in LightBDD scope| each scenario or step | first
class level|scenarios or steps declared in class| second
method level|that scenario or step only|third

### Scenario decorators

Scenario decorators allows to extend scenario execution with additional code.

The decorator class has to implement `IScenarioDecorator` interface or `IScenarioDecoratorAttribute` if it's going to be used as attribute.

Example decorator:
```c#
public class MyDecorator : IScenarioDecorator
{
    public async Task ExecuteAsync(IScenario scenario, Func<Task> scenarioInvocation)
    {
        await scenarioInvocation();
    }
}
```

or

```c#
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Class)]
public class MyDecoratorAttribute : Attribute, IScenarioDecoratorAttribute
{
    public async Task ExecuteAsync(IScenario scenario, Func<Task> scenarioInvocation)
    {
        await scenarioInvocation();
    }
        
    public int Order { get; set; }
}
```

The `ExecuteAsync` method body allows to provide custom logic, where `scenarioInvocation` delegate has to be called to proceed with the invocation.

The `scenario` parameter gives access to:
* `IScenarioInfo Info` property allowing to retrieve details about scenario,
* (since version 2.4.0) `IDependencyResolver DependencyResolver` property allowing to access [DI dependency resolver](DI-Containers-(v2.x)),
* (since version 2.4.0) `object Context` property allowing to access context object, if specified.

The `Order` property allows to specify execution order if multiple attributes are applied on a class or method.

### Step decorators

The step decorators implementation is similar to scenario counterparts.
The decorator class has to implement either `IStepDecorator` or `IStepDecoratorAttribute` interfaces:

```c#
public class MyDecorator : IStepDecorator
{
    public async Task ExecuteAsync(IStep step, Func<Task> stepInvocation)
    {
        await stepInvocation();
    }
}
```

or

```c#
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Class)]
public class MyDecoratorAttribute : Attribute, IStepDecoratorAttribute
{
    public async Task ExecuteAsync(IStep step, Func<Task> stepInvocation)
    {
        await stepInvocation();
    }
        
    public int Order { get; set; }
}
```

The `step` parameter gives access to:
* `IScenarioInfo Info` property allowing to retrieve details about scenario,
* `void Comment(string comment)` method allowing to comment step,
* (since version 2.4.0) `IDependencyResolver DependencyResolver` property allowing to access [DI dependency resolver](DI-Containers-(v2.x)),
* (since version 2.4.0) `object Context` property allowing to access context object, if specified.

## Exception handling

For both decorator types, any exception thrown by the scenario or step code will be wrapped in `ScenarioExecutionException` instance. Because of that, any decorators expecting exceptions should catch this exception instead and check `InnerException` property.

At the same time it is allowed to throw any type of exception from the decorator, as it will be wrapped with `ScenarioExecutionException` internally by LightBDD.

## Applying decorators

### Global level

The decorators can be applied globally on all scenarios or steps by registering them in LightBDD scope configuration:

```c#
void OnConfigure(LightBDDConfiguration cfg)
{
  cfg.ExecutionExtensionsConfiguration()
      .EnableScenarioDecorator<MyScenarioDecorator>()
      .EnableScenarioDecorator( () => new MyComplexScenarioDecorator("param1", "param2"))
      .EnableStepDecorator<MyStepDecorator>()
      .EnableStepDecorator( () => new MyComplexStepDecorator("param1", "param2"));
}
```

The decorators registered globally will be executed as first one, in the registration order.

### Class level

Since version 2.3.6, the decorators can be applied on class level, affecting all scenarios or steps declared in given class.

```c#
[MyScenarioDecorator1]
[MyScenarioDecorator2(Order = 2)]
[MyStepDecorator]
[MyStepDecorator2]
public class My_feature : FeatureFixture
{
    [Scenario]
    public void My_scenario_1() { /*...*/ }

    [Scenario]
    public void My_scenario_2() { /*...*/ }

    public void Given_step_1() { /*...*/ }
    public void When_step_2() { /*...*/ }
    public void Then_step_3() { /*...*/ }
}
```

The class level decorators will be executed after global ones.
When multiple decorators are applied, the `Order` property values would be used to determine execution order (lower value means first to execute).

Note: the decorator has to extend `Attribute` type and implement `I...DecoratorAttribute` interface to be applicable on class level.

### Method level

The decorators can be applied on method level as well, affecting only the annotated method.

```c#
public class My_feature : FeatureFixture
{
    [MyScenarioDecorator1]
    [MyScenarioDecorator2(Order = 2)]
    [Scenario]
    public void My_scenario_1() { /*...*/ }

    [MyScenarioDecorator1]
    [Scenario]
    public void My_scenario_2() { /*...*/ }

    [MyStepDecorator]
    public void Given_step_1() { /*...*/ }

    [MyStepDecorator]
    public void When_step_2() { /*...*/ }

    [MyStepDecorator]
    [MyStepDecorator2]
    public void Then_step_3() { /*...*/ }
}
```

The method level decorators will be executed after class ones.

When multiple decorators are applied, the `Order` property values would be used to determine execution order (lower value means first to execute).

Note: the decorator has to extend `Attribute` type and implement `I...DecoratorAttribute` interface to be applicable on class level.

_Continue reading: [Test framework integrations](Test-Framework-Integrations-(v2.x))_