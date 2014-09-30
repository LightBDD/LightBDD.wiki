### Supported step definitions

**LightBDD** offers various ways to define scenario steps as well as support various step definitions in order to best balance scenario clarity with development needs.

Depending on needs, it is possible to use:

* **simplified step syntax** allowing to define steps in most clear way,
* **extended step syntax** separating action type from step method and allowing to define parameterized steps,

with:

* **standard step methods** that shares state via test class members,
* **contextful step methods** that shares state via dedicated context object, which allows to run scenarios in parallel.

### Simplified step syntax

Simplified syntax offers the best scenario clarity:
```c#
Runner.RunScenario(

	Given_user_is_about_to_login,
	Given_user_entered_valid_login,
	Given_user_entered_valid_password,
	When_user_clicked_login_button,
	Then_login_is_successful,
	Then_welcome_message_is_returned_containing_user_name);

/* ... */
private void Given_user_is_about_to_login() { /* ... */ }
```

Scenario steps are defined as an array of delegates to step methods, where each method:
* is test class instance or static method,
* is returning void,
* is parameterless,
* cannot be a lambda expression nor anonymous method (while this constraint would not be enforced, when violated, the step name would be incorrectly determined).

### Simplified step syntax for steps with shared context
It is also possible to use simplified syntax for steps sharing context:
```c#
Runner.RunScenario<MyContext>(

	Given_user_is_about_to_login,
	Given_user_entered_valid_login,
	Given_user_entered_valid_password,
	When_user_clicked_login_button,
	Then_login_is_successful,
	Then_welcome_message_is_returned_containing_user_name);

/* ... */
private void Given_user_is_about_to_login(MyContext ctx) { /* ... */ }
```

Scenario steps are defined in the same way as above and have the same constraints, except that:
* each step method has one parameter of specified context type,
* context instance is created before scenario execution and passed to each step (it is shared within steps).
Please note that there is also an overloaded version of **RunMethod()** allowing to pass context instance explicitly.

### Extended step syntax

An extended step syntax separates action type from step method and allows to define parameterized steps:

```c#
Runner.RunScenario(

	given => Product_is_available_in_storage("desk"), //steps
	and => Product_is_available_in_storage("shelf"),
	when => Customer_buys_product("desk"),
	and => Customer_buys_product("shelf"),
	then => Invoice_is_sent_to_customer(),
	and => Invoice_contains_product_priced_at_AMOUNT_GBP("desk", 62),
	and => Invoice_contains_product_priced_at_AMOUNT_GBP("shelf", 37));

/* ... */
private void Product_is_available_in_storage(string product)
{ /* ... */ }
```

Scenario steps are defined as an array of single parameter lambda expressions, where for each expression:
* lambda parameter refers to action type (*given*, *when*, *then*, etc.),
* lambda expression is a method call expression, where called method name corresponds to step name,
* step method can accept any amount of parameters of any type, unless they are not **ref** and **out**,
* action type, step method name and passed parameters forms a step name.

Please note that action type separation allows to use the same step method as different action types in different scenarios, which is not possible in simplified syntax.

Rules for formatting parameterized step name are described in [4. Formatting Parameterized Steps](04-Formatting-Parameterized-Steps) section.

### Extended step syntax for steps with shared context

Finally, it is also possible to use extended step syntax with steps sharing context:

```c#
Runner.RunScenario<SpeditionContext>(
    (given, ctx) => ctx.There_is_an_active_customer_with_id("ABC-123"),
    (given, ctx) => ctx.Customer_has_product_in_basket("wooden shelf"),
    (given, ctx) => ctx.Customer_has_product_in_basket("wooden desk"),
    (when, ctx) => ctx.Customer_payment_has_been_finalized(),
    (then, ctx) => ctx.Product_is_dispatched_to_customer("wooden shelf"),
    (then, ctx) => ctx.Product_is_dispatched_to_customer("wooden desk"));

/* ... */
public class SpeditionContext
{
    public void Customer_has_product_in_basket(string product) 
    { 
        /* ... */
    }
    /* ... */
}
```
Scenario steps are defined in the same way as above and have the same constraints, except that:
* lambda expressions have two parameters:
  * the first one refers to action type,
  * the second one is shared context instance.
* called step methods should be declared in context type (while it is more OO way and it is recommended, it is not enforced though).
* context is instantiated before scenario execution and passed to each lambda delegate (it is shared within steps).

_Continue reading: [4. Formatting Parameterized Steps](04-Formatting-Parameterized-Steps)_