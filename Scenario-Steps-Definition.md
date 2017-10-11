Page version: **2.x** / [1.x](Scenario-Steps-Definition-(v1.x))

### Supported step definitions

**LightBDD** offers various ways to define scenario steps as well as support various step definitions in order to best balance scenario clarity with development needs.

All currently supported step definitions can be found by using one or more namespaces from **LightBDD.Framework.Scenarios** namespace.
When chosen namespace will be used a new extension methods will become available for the **Runner** property.

### Basic scenarios

Namespace: **LightBDD.Framework.Scenarios.Basic**

Basic scenarios offers the best clarity at the cost of functionality:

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
* cannot be a lambda expression nor anonymous method (while this constraint would not be enforced, when violated, the step name would be incorrectly determined),
* does not support contextual scenarios.

The example of basic scenarios can be found [here](https://github.com/LightBDD/LightBDD/blob/master/examples/LightBDD.Example.AcceptanceTests.NUnit3/Features/Login_feature.cs).

### Extended scenarios

Namespace: **LightBDD.Framework.Scenarios.Extended**

Extended scenarios offers more flexibility than basic equivalents:
* they support parameterized steps,
* they support contextual scenarios.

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

The two above examples are equivalent.

Scenario steps are defined as an array of single parameter lambda expressions, where for each expression:
* lambda parameter defines the step type (*given*, *when*, *then*, etc.), unless the special `_` name is used or since version 2.2.0 any single character name is used, then step type is determined from the method name,
* lambda expression is a method call expression, where called method name corresponds to step name,
* step method can accept any amount of parameters of any type, as long as they are not **ref** nor **out**,
* step type, step method name and passed parameters forms a step name.

The step type can be determined here in two ways:
* from a lambda parameter `given => ...` which gives more control of defining step type, but leaves the methods with less clear names,
* from the method name `_ => Given_...` or `x => Given_...` which gives a bit less control of the step type, but makes methods very clear. 

Because of higher method clarity and [Steps auto-grouping](#steps-auto-grouping) feature, the latter approach is suggested to use.

The rules for formatting parameterized step name are described in [Formatting Parameterized Steps](Formatting-Parameterized-Steps) section.

The example of extended, parameterized scenario can be found [here](https://github.com/LightBDD/LightBDD/blob/master/examples/LightBDD.Example.AcceptanceTests.NUnit3/Features/Invoice_feature.cs).

### Contextual scenarios

Namespace: **LightBDD.Framework.Scenarios.Contextual**

Normally, the scenarios are executing with no additional context and the step methods are defined in the test class.
Sometimes, it is required however to execute the scenarios with an additional context:
* if test project is structured in a way that step methods are defined in other class while test class contains only scenario methods,
* if test framework offers an ability to run tests in parallel but test methods shares the same test class instance (like it was with deprecated MbUnit).

Assuming that we have `MyContext` class, to make scenario running with an instance of this context, one of following method has to be used:

```c#
Runner.WithContext<MyContext>().RunScenario(...);
Runner.WithContext(myContext).RunScenario(...);
Runner.WithContext(() = > new MyContext("abc")).RunScenario(...);
```

Please note that instances of the context will be created just before scenario execution, if LightBDD controls the creation of the context.

While the extension methods available in this namespace does not allow to run scenarios, they allow to modify scenarios to be contextual, which can be later used by other scenario types.
Currently, only extended scenarios support contextual execution.

### Extended scenarios with scenario context

The extended scenario types works well from contextual scenarios allowing to execute scenarios with additional context.

```c#
Runner.WithContext<ContactsManagementContext>().RunScenario(

    _ => _.Given_my_contact_book_is_filled_with_contacts(),
    _ => _.When_I_remove_one_contact(),
    _ => _.Then_the_contact_book_should_not_contain_removed_contact_any_more(),
    _ => _.Then_the_contact_book_should_contains_all_other_contacts());


/* ... */
public class ContactsManagementContext
{
    public void Given_my_contact_book_is_filled_with_contacts()
    {
        /* ... */
    }
    /* ... */
}
```

```c#
Runner.WithContext<SpeditionContext>().RunScenario(

    given => given.There_is_an_active_customer_with_id("ABC-123"),
    and => and.The_customer_has_product_in_basket("wooden shelf"),
    and => and.The_customer_has_product_in_basket("wooden desk"),
    when => when.The_customer_payment_finalizes(),
    then => then.Product_should_be_dispatched_to_the_customer("wooden shelf"),
    and => and.Product_should_be_dispatched_to_the_customer("wooden desk"));

/* ... */
public class SpeditionContext
{
    public void There_is_an_active_customer_with_id()
    {
        /* ... */
    }
    /* ... */
}
```

Scenario steps are defined in the same way as for regular [Extended scenarios](#extended-scenarios) and have the same constraints, except that:
* lambda expression parameter represents also the instance of scenario context,
* called step methods should be declared in context type (while it is more OO way and it is recommended, it is not enforced though),
* context is instantiated before scenario execution and passed to each lambda delegate (it is shared with all steps of this scenario).

The example of contextual scenarios can be found [here](https://github.com/LightBDD/LightBDD/blob/master/examples/LightBDD.Example.AcceptanceTests.NUnit3/Features/Contacts_management.cs) and [here](https://github.com/LightBDD/LightBDD/blob/master/examples/LightBDD.Example.AcceptanceTests.NUnit3/Features/Product_spedition_feature.cs).

### Steps auto-grouping

The step type (`given`, `when`, `then`, `setup`) is automatically detected for steps written in:
* [Basic Scenarios](#basic-scenarios), or 
* [Extended Scenarios](#extended-scenarios) in ```_ => Given_...()``` form.

It means that scenarios displayed during execution or presented in report files would be presented in consistent manner.
If consecutive steps have the same step type, all but first step would be renamed to start with **AND**.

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

Finally, it is possible to configure auto-grouping behavior on LightBDD initialization.
The LightBDD configuration mechanism is described in section [LightBDD Configuration](LightBDD-Configuration).
It is possible to customize auto-grouping behavior with following code:

```c#
configuration.StepTypeConfiguration()
	.UpdatePredefinedStepTypes("given","when","then","but")
	.UpdateRepeatedStepReplacement("and also");
```

It is possible to disable the auto-grouping by passing empty string as RepeatedStepReplacement.

### Asynchronous scenario step execution

All currently present scenario types supports asynchronous step execution.
The following table summarizes the differences between synchronous and asynchronous methods:

* **void RunScenario(...)**<br>
  Runs scenario synchronously. Does not allow asynchronous steps.<br><br>

  Expected step signature: `void Given_...()`<br>
  Expected Runner usage: `Runner.RunScenario(...)`<br>
  Availability: basic / extended scenarios

* **Task RunScenarioAsync(...)**<br>
  Runs scenario asynchronously. Expects all steps to return `Task`. The scenario execution has to be awaited.<br>
  The usage example of `RunScenarioAsync(...)` can be found [here](https://github.com/LightBDD/LightBDD/blob/master/examples/LightBDD.Example.AcceptanceTests.NUnit3/Features/Payment_feature.cs).<br><br>

  Expected step signature: `Task Given_...()`<br>
  Expected Runner usage: `await Runner.RunScenarioAsync(...)` or `return Runner.RunScenarioAsync(...)`<br>
  Availability: basic / extended scenarios

* **Task RunScenarioActionsAsync(...)**<br>
  Runs scenario asynchronously. Allows mixing of synchronous (`void`) and asynchronous (`async void`) steps. The scenario execution has to be awaited.<br>
  The usage example of `RunScenarioActionsAsync(...)` can be found [here](https://github.com/LightBDD/LightBDD/blob/master/examples/LightBDD.Example.AcceptanceTests.NUnit3/Features/Basket_feature.cs).<br><br>

  Expected step signature: `void Given_...()` or `async void Given_...()`<br>
  Expected Runner usage: `await Runner.RunScenarioActionsAsync(...)` or `return Runner.RunScenarioActionsAsync(...)`<br>
  Availability: basic / extended scenarios

### Fluent scenarios

Namespace: **LightBDD.Framework.Scenarios.Fluent**

Since 2.3.0 version, it is possible to define scenarios in fluent way and mix basic, extended, async and sync steps together, however at the cost of test readability. 

The use case for fluent scenario definitions is when scenario is constructed in programmatic manner (like when number of steps varies on input data or other dynamic reasons).

Example code:

```c#
using LightBDD.Framework;
using LightBDD.Framework.Scenarios.Basic;
using LightBDD.Framework.Scenarios.Extended;
using LightBDD.Framework.Scenarios.Fluent;
using LightBDD.NUnit3;

/* .. */

[Label("Ticket-14")]
[Scenario]
public async Task Browsing_invoices()
{
    await Runner
        .NewScenario()
        .AddAsyncSteps(
            _ => Given_invoice("Invoice-1"),
            _ => Given_invoice("Invoice-2"))
        .AddSteps(
            When_I_request_all_historical_invoices)
        .AddSteps(
            _ => Then_I_should_see_invoices("Invoice-1", "Invoice-2"))
        .RunAsync();
}
```

The fluent scenario definition is:
* initiated with `.NewScenario()` method that can be called directly on `Runner` or `Runner.WithContext(/* ... */)`,
* finished with `.RunAsync()` that executes the scenario.

_Note: The basic syntax is available only if `.NewScenario()` is called without context._

To see example usage, please check [Invoice_history_feature.cs](https://github.com/LightBDD/LightBDD/blob/master/examples/LightBDD.Example.AcceptanceTests.NUnit3/Features/Invoice_history_feature.cs).
  
_Continue reading: [Composite Steps Definition](Composite-Steps-Definition)_