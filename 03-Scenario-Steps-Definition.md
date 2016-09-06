### Supported step definitions

**LightBDD** offers various ways to define scenario steps as well as support various step definitions in order to best balance scenario clarity with development needs.

Depending on needs, it is possible to use:

* **simplified step syntax** allowing to define steps in most clear way,
* **extended step syntax** separating step type from step method and allowing to define parameterized steps,

with:

* **standard step methods** that shares state via test class members,
* **contextful step methods** that shares state via dedicated context object, which allows to run scenarios in parallel.

### Simplified step syntax

Simplified syntax offers the best scenario clarity:
```c#
Runner.RunScenario(

	Given_the_user_is_about_to_login,
	Given_the_user_entered_valid_login,
	Given_the_user_entered_valid_password,
	When_the_user_clicks_login_button,
	Then_the_login_operation_should_be_successful,
	Then_a_welcome_message_containing_user_name_should_be_returned);

/* ... */
private void Given_the_user_is_about_to_login() { /* ... */ }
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

	Given_the_user_is_about_to_login,
	Given_the_user_entered_valid_login,
	Given_the_user_entered_valid_password,
	When_the_user_clicks_login_button,
	Then_the_login_operation_should_be_successful,
	Then_a_welcome_message_containing_user_name_should_be_returned);

/* ... */
private void Given_the_user_is_about_to_login(MyContext ctx) { /* ... */ }
```

Scenario steps are defined in the same way as above and have the same constraints, except that:
* each step method has one parameter of specified context type,
* context instance is created before scenario execution and passed to each step (it is shared within steps).
Please note that there is also an overloaded version of **RunMethod()** allowing to pass context instance explicitly.

### Extended step syntax

An extended step syntax separates step type from step method and allows to define parameterized steps:

```c#
Runner.RunScenario(

	given => Product_is_available_in_product_storage("wooden desk"),
	and   => Product_is_available_in_product_storage("wooden shelf"),
	when  => Customer_buys_product("wooden desk"),
	and   => Customer_buys_product("wooden shelf"),
	then  => An_invoice_should_be_sent_to_the_customer(),
	and   => The_invoice_should_contain_product_with_price_of_AMOUNT("wooden desk", 62),
	and   => The_invoice_should_contain_product_with_price_of_AMOUNT("wooden shelf", 37));

/* ... */
private void Product_is_available_in_product_storage(string product)
{ /* ... */ }
```

Scenario steps are defined as an array of single parameter lambda expressions, where for each expression:
* lambda parameter refers to step type (*given*, *when*, *then*, etc.),
* lambda expression is a method call expression, where called method name corresponds to step name,
* step method can accept any amount of parameters of any type, as long as they are not **ref** nor **out**,
* step type, step method name and passed parameters forms a step name.

Please note that step type separation allows to use the same step method as different step types in different scenarios, which is not possible in simplified syntax.

Rules for formatting parameterized step name are described in [4. Formatting Parameterized Steps](04-Formatting-Parameterized-Steps) section.

### Extended step syntax for steps with shared context

Similarly to the simplified step syntax, it is also possible to use extended step syntax with steps sharing context:

```c#
Runner.RunScenario<SpeditionContext>(
	(given, ctx) => ctx.There_is_an_active_customer_with_id("ABC-123"),
	(and, ctx)   => ctx.The_customer_has_product_in_basket("wooden shelf"),
	(and, ctx)   => ctx.The_customer_has_product_in_basket("wooden desk"),
	(when, ctx)  => ctx.The_customer_payment_finalizes(),
	(then, ctx)  => ctx.Product_should_be_dispatched_to_the_customer("wooden shelf"),
	(and, ctx)   => ctx.Product_should_be_dispatched_to_the_customer("wooden desk"));

/* ... */
public class SpeditionContext
{
    public void The_customer_has_product_in_basket(string product) 
    { 
        /* ... */
    }
    /* ... */
}
```
Scenario steps are defined in the same way as above and have the same constraints, except that:
* lambda expressions have two parameters:
  * the first one refers to step type,
  * the second one is shared context instance.
* called step methods should be declared in context type (while it is more OO way and it is recommended, it is not enforced though).
* context is instantiated before scenario execution and passed to each lambda delegate (it is shared within steps).

### Mixed step syntax

Finally it is possible to mix together steps written with simplified and extended syntax.
Such behavior is useful in two scenarios:
* during migration from one style to another, where it is possible to gradually migrate scenarios from one syntax to another,
* if team prefers to use a parameterized step methods with step type being a part of method name (i.e. methods starting from `Given_`, `When_`, `Then_`).

A scenario written in this way would look as follows:
```c#
Runner.RunScenario(

	_ => Given_product_is_available_in_product_storage("wooden desk"),
	_ => Given_product_is_available_in_product_storage("wooden shelf"),
	_ => When_customer_buys_product("wooden desk"),
	_ => When_customer_buys_product("wooden shelf"),
	_ => Then_an_invoice_should_be_sent_to_the_customer(),
	_ => Then_the_invoice_should_contain_product_with_price_of_AMOUNT("wooden desk", 62),
	_ => Then_the_invoice_should_contain_product_with_price_of_AMOUNT("wooden shelf", 37));

/* ... */
private void Given_product_is_available_in_product_storage(string product)
{ /* ... */ }
```

or even

```c#
Runner.RunScenario(

	_ => Given_the_user_is_about_to_login(),
	_ => Given_the_user_entered_valid_login(),
	_ => Given_the_user_entered_valid_password(),
	when => The_user_clicks_login_button(),
	then => The_login_operation_should_be_successful(),
	and => A_welcome_message_containing_user_name_should_be_returned());
```

### Steps auto-grouping

Since version 1.7.0, the step type (`given`, `when`, `then`, `setup`) is automatically detected for steps written in:
* simplified syntax, or 
* extended syntax, but used with ```_ => Given_...()``` form.

It means that scenarios displayed during execution or presented in report files would be presented in consistent manner.

Also, since this version, if consecutive steps have the same step type, all but first step would be renamed to start with **AND**.

With this behavior, the following scenario:
```c#
Runner.RunScenario(

	Given_the_user_is_about_to_login,
	Given_the_user_entered_valid_login,
	Given_the_user_entered_valid_password,
	When_the_user_clicks_login_button,
	Then_the_login_operation_should_be_successful,
	Then_a_welcome_message_containing_user_name_should_be_returned);
```
would result with output like:
```
GIVEN the user is about to login
AND the user entered valid login
AND the user entered valid password
WHEN the user clicks login button
THEN the login operation should be successful
AND a welcome message containing user name should be returned
```

Please note that auto-grouping would not be applied to scenarios like:
```c#
Runner.RunScenario(

	given => the_user_is_about_to_login(),
	given => the_user_entered_valid_login(),
	given => the_user_entered_valid_password(),
	when  => the_user_clicks_login_button(),
	then  => the_login_operation_should_be_successful(),
	then  => a_welcome_message_containing_user_name_should_be_returned());
```
as here, user has ability to specify step type explicitly.

Finally, it is possible to configure auto-grouping behavior in **app.config** file.
The following example shows a default configuration:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="lightbdd" type="LightBDD.Configuration.LightBDDConfiguration, LightBDD"/>
  </configSections>
  <lightbdd>
    <stepTypes predefined="given,when,then,setup" repeatedStepReplacement="and"/>
  </lightbdd>
</configuration>
```

The above configuration would be used if **stepTypes** element is not provided.
If **stepTypes** exists, then:
* **predefined** attribute allows to specify a comma separated list of step types that should be detected,
* **repeatedStepReplacement** attribute specifies a replacement action.
If **stepTypes** element is present but **repeatedStepReplacement** is not present or is empty, the auto-grouping would be disabled.

Finally, it is possible to specify multi-word step types and replacement, however they have to be space separated (not underscore):
```xml
<stepTypes predefined="given,when,then,setup" repeatedStepReplacement="and also"/>
```

_Continue reading: [4. Formatting Parameterized Steps](04-Formatting-Parameterized-Steps)_