* [Scenario state management](#scenario-state-management)
  * [Sharing state via feature fixture members](#sharing-state-via-feature-fixture-members)
  * [Sharing state via context members](#sharing-state-via-context-members)
  * [Sharing state via step method parameters](#sharing-state-via-step-method-parameters)
  * [Business vs internal state](#business-vs-internal-state)
  * [Ensuring state is initialized](#ensuring-state-is-initialized)

## Scenario state management

The typical scenario is composed of setup (`given`), action (`when`) and assertion(s) (`then`). 

In LightBDD, such scenario steps are represented by methods. While in some cases it is possible to write steps not interacting directly with themselves, in most cases they have to share some state, like in this scenario:
```c#
Runner.RunScenario(
    Given_a_basket,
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

..TBD...

### Sharing state via context members

..TBD...

### Sharing state via step method parameters

..TBD...

### Business vs internal state

..TBD...

### Ensuring state is initialized

..TBD...