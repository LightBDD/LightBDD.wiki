### Supported step definitions

**LightBDD** offers various ways to define scenario steps as well as support various step definitions in order to best balance scenario clarity with development needs.

Depending on needs, it is possible to use:
1. **simplified step syntax** allowing to define steps in most clear way,
2. **extended step syntax** separating action type from step method and allowing to define parameterized steps,
with:
A. **standard step methods** that shares state via test class members,
B. **contextful step methods** that shares state via dedicated context object, which allows to run scenarios in parallel.

### Simplified step syntax

Simplified syntax offers best scenario clarity:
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
* each step method has one parameter of MyContext type,
* MyContext type instance is created before scenario execution and passed to each step (it is shared within steps).
Please note that there is also an overloaded version of **RunMethod()** allowing to pass context instance explicitly.

### Extended step syntax