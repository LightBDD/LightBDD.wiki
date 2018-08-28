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

..TBD...

### Sharing state via step method parameters

..TBD...

## Practices and patterns

### Business vs internal state

..TBD...

### Ensuring state is initialized

..TBD...

### Maintaining code readability

..TBD.. (talk on keeping features small and focused on similar logic and state, encapsulate state to context objects if needed, split classes, read next page)

_Continue reading: [Code reuse patterns in LightBDD](code-reuse-patterns-in-lightbdd)_