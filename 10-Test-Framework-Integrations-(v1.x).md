Page version: [2.x](10-Test-Framework-Integrations) / **1.x**

### LightBDD.NUnit
[NUnit](http://www.nunit.org/) is a first framework that was supported by **LightBDD**, available since version *1.0.0*.

```c#
[Description(
@"In order to buy products
As a customer
I want to add products to basket")]
[TestFixture]
[Label("Story-4")]
public partial class Basket_feature
{
    [Test]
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

In addition to standard LightBDD behavior a following list of NUnit specific features/types are supported:

* **DescriptionAttribute** - this attribute is recognized and have the same meaning like LightBDD **FeatureDescriptionAttribute**,
* **CategoryAttribute** - this attribute is recognized and have the same meaning like LightBDD **ScenarioCategoryAttribute**,
* **Assert.Ignore()** and **Assert.Inconclusive()** - those assertions effects with scenario with **Ignored** status.

The **FeatureFixture** class uses **ConsoleProgressNotifier** by default to report execution progress.

### LightBDD.NUnit3
Since LightBDD version *1.7.1* the NUnit 3.X series are also supported. While a different LightBDD package has to be used for NUnit3, the integration code looks the same as for standard LightBDD.NUnit integration.

### LightBDD.MbUnit
[MbUnit](https://code.google.com/p/mb-unit/) support is available since version *1.2.0*.

```c#
[Description(
@"In order to buy products
As a customer
I want to add products to basket")]
[TestFixture]
[Label("Story-4")]
public partial class Basket_feature
{
    [Test]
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

In addition to standard LightBDD behavior a following list of MbUnit specific features/types are supported:

* **DescriptionAttribute** - this attribute is recognized and have the same meaning like LightBDD **FeatureDescriptionAttribute**,
* **CategoryAttribute** - this attribute is recognized and have the same meaning like LightBDD **ScenarioCategoryAttribute**,
* **Assert.Inconclusive()** - those assertions effects with scenario with **Ignored** status.

The **FeatureFixture** class uses **ConsoleProgressNotifier** by default to report execution progress.

### LightBDD.MsTest
[MsTest](http://msdn.microsoft.com/en-us/library/ms243147) support is available since version *1.5.1*.

```c#
[FeatureDescription(
@"In order to buy products
As a customer
I want to add products to basket")]
[TestClass]
[Label("Story-4")]
public partial class Basket_feature
{
    [TestMethod]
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

In addition to standard LightBDD behavior a following list of MsTest specific features/types are supported:

* **TestCategoryAttribute** - this attribute is recognized and have the same meaning like LightBDD **ScenarioCategoryAttribute**,
* **Assert.Inconclusive()** - those assertions effects with scenario with **Ignored** status.

The **FeatureFixture** class uses **ConsoleProgressNotifier** by default to report execution progress.

Please note that MsTest instantiates a new test instance for each test method. Because the same instance of **BDDRunner** has to be used for all tests in given test class, a dedicated **BDDRunnerFactory** class is available and it is used by **FeatureFixture** to retrieve proper **BDDRunner** instance.

### LightBDD.XUnit
[xUnit](http://xunit.github.io/) is available since version *1.7.0*.

```c#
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

Due to a slightly different xUnit nature (in comparison to previous testing frameworks), a following list of LightBDD.XUnit specific extensions are available:

* **ScenarioAttribute** - combines **FactAttribute** and **TheoryAttribute**, allowing to run parameterized and parameterless test methods,
* **ScenarioAssert.Ignore()** - behaves like Assert.Ignore()/Assert.Inconclusive() methods in other frameworks. It stops current test execution, marking it 'Skipped' in xUnit report and 'Ignored' in LightBDD. It works only for tests annotated with **ScenarioAttribute**.

While **LightBDD** works with tests annotated with **FactAttribute** and **TheoryAttribute**, it is recommended to use LightBDD.XUnit specific **ScenarioAttribute**.

The **FeatureFixture** class uses **SimplifiedConsoleProgressNotifier** and **XUnitOutputProgressNotifier** by default to report execution progress.

Please note that xUnit instantiates a new test instance for each test method. Because the same instance of **BDDRunner** has to be used for all tests in given test class, a dedicated **BDDRunnerFactory** class is available and it is used by **FeatureFixture** to retrieve proper **BDDRunner** instance.