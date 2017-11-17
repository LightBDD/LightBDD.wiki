Page version: **2.x** / [1.x](Test-Framework-Integrations-(v1.x))

### LightBDD.NUnit3
**LightBDD** supports [NUnit](http://www.nunit.org/) series 3.x on:
* .NET Framework (>= 4.5)
* .NET Standard (>=1.6)

```c#
[assembly: LightBddScope]

[Description(
@"In order to buy products
As a customer
I want to add products to basket")]
[Label("Story-4")]
public partial class Basket_feature
{
    [Scenario]
    [Label("Ticket-6")]
    [Category(Categories.Sales)]
    public void No_product_in_stock()
    {
        Runner.RunScenario(
            Given_product_is_out_of_stock,
            When_customer_adds_it_to_the_basket,
            Then_the_product_addition_should_be_unsuccessful,
            Then_the_basket_should_not_contain_the_product);
    }
}
```

The NUnit [Test] attribute is replaced by [Scenario] attribute, which is required to run the LightBDD scenarios.

The **LightBddScopeAttribute** is present and has to be used in test assembly in order to support LightBDD.
It is possible to make a subclass of this attribute and use it instead, which would allow to customize LightBDD configuration.

In addition to standard LightBDD behavior a following list of NUnit specific features/types are supported:

* **DescriptionAttribute** - this attribute is recognized and have the same meaning like LightBDD **FeatureDescriptionAttribute**,
* **CategoryAttribute** - this attribute is recognized and have the same meaning like LightBDD **ScenarioCategoryAttribute**,
* **Assert.Ignore()** and **Assert.Inconclusive()** - those assertions effects with scenario with **Ignored** status.

The **DefaultProgressNotifier** is used by default to report execution progress for scenarios, while feature progress is not reported.

**Note:** Please note that by default `dotnet test` command does not print any output during test execution, except situation when test fails. It is possible to force it to print output by enabling console logging with normal verbosity: `dotnet test --logger:"console;verbosity=normal"`, however the scenario output will be displayed only upon test completion not during its execution. An alternative is to use `nunit3-console.exe` from [NUnit.ConsoleRunner](https://www.nuget.org/packages/NUnit.ConsoleRunner/) package to run tests, but also in this case, the runner will print output after the test is executed.

### LightBDD.NUnit2
**LightBDD** supports [NUnit](http://www.nunit.org/) series 2.x on:
* .NET Framework (>=4.5)

```c#
[assembly: LightBddScope]

[Description(
@"In order to buy products
As a customer
I want to add products to basket")]
[Label("Story-4")]
public partial class Basket_feature
{
    [Scenario]
    [Label("Ticket-6")]
    [Category(Categories.Sales)]
    public void No_product_in_stock()
    {
        Runner.RunScenario(
            Given_product_is_out_of_stock,
            When_customer_adds_it_to_the_basket,
            Then_the_product_addition_should_be_unsuccessful,
            Then_the_basket_should_not_contain_the_product);
    }
}
```

The NUnit [Test] attribute is replaced by [Scenario] attribute, which is required to run the LightBDD scenarios.

The **LightBddScopeAttribute** is present and has to be used in test assembly in order to support LightBDD.
It is possible to make a subclass of this attribute and use it instead, which would allow to customize LightBDD configuration.

In addition to standard LightBDD behavior a following list of NUnit specific features/types are supported:

* **DescriptionAttribute** - this attribute is recognized and have the same meaning like LightBDD **FeatureDescriptionAttribute**,
* **CategoryAttribute** - this attribute is recognized and have the same meaning like LightBDD **ScenarioCategoryAttribute**,
* **Assert.Ignore()** and **Assert.Inconclusive()** - those assertions effects with scenario with **Ignored** status.

The **DefaultProgressNotifier** is used by default to report execution progress for scenario and feature progress.

### LightBDD.MsTest2
**LightBDD** supports [MSTest.TestFramework](https://www.nuget.org/packages/MSTest.TestFramework) on:
* .NET Framework (>=4.5)
* .NET Standard (>=1.3)

```c#
[TestClass]
public class LightBddIntegration
{
    [AssemblyInitialize]
    public static void Setup(TestContext testContext) { LightBddScope.Initialize(); }
    [AssemblyCleanup]
    public static void Cleanup() { LightBddScope.Cleanup(); }
}

[FeatureDescription(
@"In order to buy products
As a customer
I want to add products to basket")]
[TestClass]
[Label("Story-4")]
public partial class Basket_feature
{
    [Scenario]
    [Label("Ticket-6")]
    [TestCategory(Categories.Sales)]
    public void No_product_in_stock()
    {
        Runner.RunScenario(
            Given_product_is_out_of_stock,
            When_customer_adds_it_to_the_basket,
            Then_the_product_addition_should_be_unsuccessful,
            Then_the_basket_should_not_contain_the_product);
    }
}
```

The MsTest [TestMethod] attribute is replaced by [Scenario] attribute, which is required to run the LightBDD scenarios.

The test assembly has to contain a class with:
* an **[AssemblyInitialize]** annotated setup method has to be present and call **LightBddScope.Initialize()**,
* an **[AssemblyCleanup]** annotated setup method has to be present and call **LightBddScope.Cleanup()**.
The class initializing LightBDD scope can customize the configuration by passing configuration delegate to **LightBddScope.Initialize()** method.

In addition to standard LightBDD behavior a following list of MsTest specific features/types are supported:

* **TestCategoryAttribute** - this attribute is recognized and have the same meaning like LightBDD **ScenarioCategoryAttribute**,
* **Assert.Inconclusive()** - those assertions effects with scenario with **Ignored** status.

The **DefaultProgressNotifier** is used by default to report execution progress for both features and scenarios.

Please note that MsTest instantiates a new test instance for each test method. Because the same instance of **BDDRunner** has to be used for all tests in given test class, a dedicated **BDDRunnerFactory** class is available and it is used by **FeatureFixture** to retrieve proper **BDDRunner** instance.

**Note:** Please note that by default `dotnet test` command does not print any output during test execution, except situation when test fails. It is possible to force it to print output by enabling console logging with normal verbosity: `dotnet test --logger:"console;verbosity=normal"`, however the scenario output will be displayed only upon test completion not during its execution.

### LightBDD.XUnit2
**LightBDD** supports [xUnit](http://xunit.github.io/) series 2.x on:
* .NET Framework (>=4.5)
* .NET Standard (>=1.3)

```c#
[assembly: LightBddScope]

[FeatureDescription(
@"In order to buy products
As a customer
I want to add products to basket")]
[Label("Story-4")]
public partial class Basket_feature
{
    [Scenario]
    [Label("Ticket-6")]
    [ScenarioCategory(Categories.Sales)]
    public void No_product_in_stock()
    {
        Runner.RunScenario(
            Given_product_is_out_of_stock,
            When_customer_adds_it_to_the_basket,
            Then_the_product_addition_should_be_unsuccessful,
            Then_the_basket_should_not_contain_the_product);
    }
}
```

The XUnit [Fact]/[Theory] attributes are replaced by [Scenario] attribute, which is required to run the LightBDD scenarios.

The **LightBddScopeAttribute** is present and has to be used in test assembly in order to support LightBDD.
It is possible to make a subclass of this attribute and use it instead, which would allow to customize LightBDD configuration.

The **StepExecution.Current.IgnoreScenario()** method is available and it behaves like Assert.Ignore()/Assert.Inconclusive() methods in other frameworks. It stops current test execution, marking it 'Skipped' in xUnit report and 'Ignored' in LightBDD.

The **FeatureFixture** class uses **ParallelProgressNotifier** by default to report execution progress of scenarios and features.
The **FeatureFixture** constructor requires **ITestOutputHelper** parameter to be provided in order to properly initialize progress notifiers.

**Note:** Please note that by default `dotnet test` command does not print any output during test execution, except situation when test fails. It is possible to force it to print output by enabling console logging with normal verbosity: `dotnet test --logger:"console;verbosity=normal"`, however the scenario output will be displayed only upon test completion not during its execution.

To see the progress of all scenarios during their execution, please use `xunit.console.exe` from [xunit.runner.console](https://www.nuget.org/packages/xunit.runner.console/) package or `dotnet xunit` command.

_Continue reading: [LightBDD Configuration](LightBDD-Configuration)_