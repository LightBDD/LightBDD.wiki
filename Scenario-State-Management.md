* [Scenario state management](#scenario-state-management)
  * [Sharing state via feature fixture members](#sharing-state-via-feature-fixture-members)
  * [Sharing state via context members](#sharing-state-via-context-members)
  * [Sharing state via step method parameters](#sharing-state-via-step-method-parameters)
* [Practices and patterns](#practices-and-patterns)
  * [Business vs internal state](#business-vs-internal-state)
  * [Ensuring state is initialized](#ensuring-state-is-initialized)
  * [Maintaining code readability](#maintaining-code-readability)

## Scenario state management

The typical scenario is composed of setup (`given`), action (`when`) and assertion(s) (`then`). 

In LightBDD, such scenario steps are represented by methods. While in some cases it is possible to write steps not interacting directly with themselves, in most cases they have to share some state, like in this scenario:
```c#
Runner.RunScenario(
    Given_an_empty_basket,
    When_I_add_blue_sweater,
    And_I_add_red_sweater,
    Then_the_basket_should_contain_two_sweaters
);
```
where the steps here shares information about basket and sweaters.

LightBDD allows to share scenario state between steps in following ways:
* via feature fixture fields / properties,
* via context fields / properties,
* via step method parameters.

**Note:** LightBDD **does not support** step methods returning state nor sharing it this way (more information on step method signature can be found on [Scenario Steps Definition](Scenario-Steps-Definition) and [Composite Steps Definition](Composite-Steps-Definition) wiki page).

### Sharing state via feature fixture members

Using feature fixture members is the easiest and most typical way of sharing state between scenario steps. It bases on the same concept that is used in writing regular unit tests, where test class methods uses class fields and properties to hold state they are working on. NUnit users are definitely familiar with the `[SetUp]/[TearDown]` attributes and the methods preparing / cleaning-up the system under test to execute test against. XUnit users would think here about using constructors and `IDisposable` interfaces. Regardless the test framework, users write also helper methods that modifies the test state and are used by multiple tests within the test class.

In LightBDD, the same approach can be used, where the `given` steps initializes test object state, `when` steps performs action against the system and `then` steps performs asserts the outcome.

A very simplistic implementation of the above scenario could look like this:
```c#
using LightBDD.Framework.Scenarios.Basic;

public class Basket_management : FeatureFixture
{
    [Scenario]
    public void Adding_items()
    {
        Runner.RunScenario(
            Given_an_empty_basket,
            When_I_add_red_sweater,
            And_I_add_blue_sweater,
            Then_the_basket_should_contain_two_sweaters);
    }

    /* Steps part */
    private Basket _basket;

    private void Given_an_empty_basket()
    {
        _basket = new Basket();
    }

    private void When_I_add_red_sweater()
    {
        _basket.Add(new Sweater("red"));
    }

    private void And_I_add_blue_sweater()
    {
        _basket.Add(new Sweater("blue"));
    }

    private void Then_the_basket_should_contain_two_sweaters()
    {
        Assert.Equal(2, _basket.Items.OfType<Sweater>().Count());
    }
}
```

### Sharing state via context members

Sometimes using the feature class to share state is not suitable.

Let's take a look at following code:
```c#
public class Basket_management : FeatureFixture
{
    [Scenario]
    public void Adding_items()
    {
        Runner.RunScenario(
            Given_an_empty_basket,
            When_I_add_red_sweater,
            And_I_add_blue_sweater,
            Then_the_basket_should_contain_two_sweaters);
    }

    [Scenario]
    public void Removing_items()
    {
        Runner.RunScenario(
            Given_a_basket_with_red_sweater,
            When_I_remove_the_sweater,
            Then_the_basket_should_be_empty);
    }

    /* Steps part */
    private Basket _basket;

    private void Given_an_empty_basket()
    {
        _basket = new Basket();
    }

    private void Given_a_basket_with_red_sweater()
    {
        Given_an_empty_basket();
        When_I_add_red_sweater();
    }

    private void When_I_add_red_sweater()
    {
        _basket.Add(new Sweater("red"));
    }

    private void And_I_add_blue_sweater()
    {
        _basket.Add(new Sweater("blue"));
    }

    private void When_I_remove_the_sweater()
    {
        _basket.Remove(_basket.Items.OfType<Sweater>().First());
    }

    private void Then_the_basket_should_contain_two_sweaters()
    {
        Assert.AreEqual(2, _basket.Items.OfType<Sweater>().Count());
    }

    private void Then_the_basket_should_be_empty()
    {
        Assert.IsEmpty(_basket.Items);
    }
}
```

This time, there are two scenarios. If we implement basket and run it with nunit 3 or xunit 2 (after porting `Assert` code to xunit) the tests will pass.

However, if we decide to run all our tests in parallel by adding `[assembly: Parallelizable(ParallelScope.All)]` in nunit,  we may get a following outcome:
```
SCENARIO: Removing items
  STEP 1/3: GIVEN a basket with red sweater...
  STEP 1/3: GIVEN a basket with red sweater (Passed after 11ms)
  STEP 2/3: WHEN I remove the sweater...
  STEP 2/3: WHEN I remove the sweater (Passed after 1ms)
  STEP 3/3: THEN the basket should be empty...
  STEP 3/3: THEN the basket should be empty (Failed after 63ms)
  SCENARIO RESULT: Failed after 117ms
    Step 3: NUnit.Framework.AssertionException :   Expected: <empty>
    	  But was:  < <BasketTests.Sweater>, <BasketTests.Sweater> >
    	
    	at BasketTests.Basket_management.Then_the_basket_should_be_empty()
    	at LightBDD.Framework.Scenarios.Basic.Implementation.BasicStepCompiler.StepExecutor.Execute(Object context, Object[] args)
```

We are getting this issue because nunit is using the same instance of the test class, and because we requested to run all the test methods in parallel, we have got the race condition between scenarios accessing and overriding the `_basket` field of the same instance. _By the way, if we use `[assembly: ClassCollectionBehavior(AllowTestParallelization = true)]` attribute (described on [Test-Framework-Integrations wiki page, LightBDD.XUnit2 section](Test-Framework-Integrations#lightbddxunit2)) and run the same tests with xunit framework, they will pass despite running in parallel as xunit instantiates the test class object per test._

In such situation, it is possible to define context objects and use them in [scenario](Scenario-Steps-Definition#contextual-scenarios) (or [composite step](Composite-Steps-Definition)) while still using the favorite test framework.

Conceptually, sharing the state with context classes is not much different than via feature fixture members, except the fact that state and step methods are implemented in the context class. The context class is instantiated in each scenario method and used to call all the steps.

```c#
using LightBDD.Framework.Scenarios.Contextual;
using LightBDD.Framework.Scenarios.Extended;

class BasketContext
{
    private Basket _basket;

    public void Given_an_empty_basket()
    {
        _basket = new Basket();
    }

    public void Given_a_basket_with_red_sweater()
    {
        Given_an_empty_basket();
        When_I_add_red_sweater();
    }

    public void When_I_add_red_sweater()
    {
        _basket.Add(new Sweater("red"));
    }

    public void And_I_add_blue_sweater()
    {
        _basket.Add(new Sweater("blue"));
    }

    public void When_I_remove_the_sweater()
    {
        _basket.Remove(_basket.Items.OfType<Sweater>().First());
    }

    public void Then_the_basket_should_contain_two_sweaters()
    {
        Assert.AreEqual(2, _basket.Items.OfType<Sweater>().Count());
    }

    public void Then_the_basket_should_be_empty()
    {
        Assert.IsEmpty(_basket.Items);
    }
}

public class Basket_management : FeatureFixture
{
    [Scenario]
    public void Adding_items()
    {
        Runner
            .WithContext<BasketContext>()
            .RunScenario(
                x => x.Given_an_empty_basket(),
                x => x.When_I_add_red_sweater(),
                x => x.And_I_add_blue_sweater(),
                x => x.Then_the_basket_should_contain_two_sweaters());
    }

    [Scenario]
    public void Removing_items()
    {
        Runner
            .WithContext<BasketContext>()
            .RunScenario(
                x => x.Given_a_basket_with_red_sweater(),
                x => x.When_I_remove_the_sweater(),
                x => x.Then_the_basket_should_be_empty());
    }
}
```

As it is presented above, steps and the `_basket` field has been extracted to `BasketContext` and the steps have been made public.

Each scenario implementation has been changed as well:
* `.WithContext<BasketContext>()` has been added to instruct runner that scenario uses context object,
* `.RunScenario()` has been changed to use [extended syntax](Scenario-Steps-Definition#extended-scenarios) to allow calling steps on the context instance via `x` lambda parameter.

After this change, scenarios are executed against different instances of the context classes, making them passing even if run in parallel in nunit.

The usage of context classes, while more complex, brings additional benefits as well:
* it allows to encapsulate the logic around specific features and use in various fixtures, without need of using inheritance hierarchy (so it is cleaner and more flexible),
* it works well with steps implemented as extension methods, so the example `x => x.Then_response_should_have_status_code(HttpStatusCode.Ok)` step could be implemented as extension method and used on any context class, as long as it is related to handling HTTP requests,
* it allows to use dependency injections, described on the [DI Containers](DI-Containers#using-di-containers-in-contextual-scenarios) wiki page,
* finally, it allows to compose context objects, which is described [later in this page](#composing-context-objects).

### Sharing state via step method parameters

The [extended scenario syntax](Scenario-Steps-Definition#extended-scenarios) allows to use parameterized steps and pass state this way.

The parameterized steps allows to reduce the number of methods by making them more generic purpose:
```c#
public class Basket_management : FeatureFixture
{
    [Scenario]
    public void Adding_items()
    {
        Runner.RunScenario(
            _ => Given_an_empty_basket(),
            _ => When_I_add_COLOR_sweater("red"),
            _ => When_I_add_COLOR_sweater("blue"),
            _ => Then_the_basket_should_contain_COUNT_sweaters(2));
    }

    /* Steps part */
    private Basket _basket;

    private void Given_an_empty_basket()
    {
        _basket = new Basket();
    }

    private void When_I_add_COLOR_sweater(string color)
    {
        _basket.Add(new Sweater(color));
    }

    private void Then_the_basket_should_contain_COUNT_sweaters(int count)
    {
        Assert.Equal(count, _basket.Items.OfType<Sweater>().Count());
    }
}
```

```
SCENARIO: Adding items
  STEP 1/4: GIVEN an empty basket...
  STEP 1/4: GIVEN an empty basket (Passed after 10ms)
  STEP 2/4: WHEN I add "red" sweater...
  STEP 2/4: WHEN I add "red" sweater (Passed after <1ms)
  STEP 3/4: AND I add "blue" sweater...
  STEP 3/4: AND I add "blue" sweater (Passed after <1ms)
  STEP 4/4: THEN the basket should contain "2" sweaters...
  STEP 4/4: THEN the basket should contain "2" sweaters (Passed after 4ms)
  SCENARIO RESULT: Passed after 66ms
```

The above example represents the most typical usage of parameterized steps, where all parameters are constants specified in the scenario. LightBDD allows however to make scenarios a bit more dynamic, as it allows to pass any expressions (almost*) as step parameters, including ones using scenario state.

_* any expressions that can be represented as [expression tree](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/expression-trees/) are supported, except ref/out method calls_

Let's see the following example to visualize it better:
```c#
public class Basket_management : FeatureFixture
{
    [Scenario]
    public void Pricing_basket()
    {
        Runner.RunScenario(
            _ => Given_an_empty_basket(),
            _ => When_I_add_COLOR_sweater_with_price_EUR("red", 20),
            _ => When_I_add_COLOR_sweater_with_price_EUR("blue", 15),
            _ => Then_all_items_in_the_basket_should_cost_EUR(_basket.Items.Sum(x => x.Price)),

            _ => When_I_add_COLOR_sweater_with_price_EUR("yellow", 20),
            _ => Then_all_items_in_the_basket_should_cost_EUR(_basket.Items.Sum(x => x.Price)));
    }

    /* Steps part */

    private Basket _basket;

    private void Given_an_empty_basket()
    {
        _basket = new Basket();
    }

    private void When_I_add_COLOR_sweater_with_price_EUR(string color, int price)
    {
        _basket.Add(new Sweater(color, price));
    }

    private void Then_all_items_in_the_basket_should_cost_EUR(int cost)
    {
        Assert.Equal(cost, _basket.TotalCost);
    }
}
```
```
SCENARIO: Pricing basket
  STEP 1/6: GIVEN an empty basket...
  STEP 1/6: GIVEN an empty basket (Passed after 11ms)
  STEP 2/6: WHEN I add "red" sweater with price "20" EUR...
  STEP 2/6: WHEN I add "red" sweater with price "20" EUR (Passed after <1ms)
  STEP 3/6: AND I add "blue" sweater with price "15" EUR...
  STEP 3/6: AND I add "blue" sweater with price "15" EUR (Passed after <1ms)
  STEP 4/6: THEN all items in the basket should cost "35" EUR...
  STEP 4/6: THEN all items in the basket should cost "35" EUR (Passed after 4ms)
  STEP 5/6: WHEN I add "yellow" sweater with price "20" EUR...
  STEP 5/6: WHEN I add "yellow" sweater with price "20" EUR (Passed after <1ms)
  STEP 6/6: THEN all items in the basket should cost "55" EUR...
  STEP 6/6: THEN all items in the basket should cost "55" EUR (Passed after <1ms)
  SCENARIO RESULT: Passed after 74ms
```

As presented above, the `Then_all_items_in_the_basket_should_cost_EUR()` step uses the **current** basket state to calculate the expected cost. This is because all the parameters evaluation is done during step execution. _It is worth to mention that an additional effort has been made to ensure that parameter expression is evaluated once, so even the side effect expressions are safe to use (as long as this is the developer intention)._

## Practices and patterns

### Business vs internal state

..TBD...

### Ensuring state is initialized

### Composing context objects

..TBD...

### Maintaining code readability

..TBD.. (talk on keeping features small and focused on similar logic and state, encapsulate state to context objects if needed, split classes, read next page)

_Continue reading: [Code reuse patterns in LightBDD](code-reuse-patterns-in-lightbdd)_