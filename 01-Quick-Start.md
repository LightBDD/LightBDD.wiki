Page version: **2.x** / [1.x](01-Quick-Start-(v1.0))

The acceptance tests written with **LightBDD** are represented by partial feature class, split between two files:
* acceptance tests definition part containing easy to read scenarios,
* implementation part containing scenario test implementation.

The first part contains:
* optional feature description and label,
* list of scenario methods with optional label and body with Runner executing scenario steps. 

```c#
[TestFixture]
[FeatureDescription(
@"In order to access personal data
As an user
I want to login into system")] //feature description
[Label("Story-1")]
public partial class Login_feature //feature name
{
	[Scenario]
	[Label("Ticket-1")]
	[ScenarioCategory(Categories.Security)]
	public void Successful_login() //scenario name
	{
		Runner.RunScenario(

			Given_the_user_is_about_to_login, //scenario steps
			Given_the_user_entered_valid_login,
			Given_the_user_entered_valid_password,
			When_the_user_clicks_login_button,
			Then_the_login_operation_should_be_successful,
			Then_a_welcome_message_containing_user_name_should_be_returned);
	}
}
```

The second part contains:
* implementation of all step methods
* set up / tear down methods
* inheritance of *FeatureFixture* base class (it is strongly recommended, however it is possible also to not have it - please see [8. Feature Fixture](08-Feature-Fixture) section).

```c#
public partial class Login_feature : FeatureFixture
{
	/* scenario data */
	/* set up / tear down methods */

	private void Given_the_user_is_about_to_login()
	{
		_loginService = new LoginService();
		_loginService.AddUser(_validUserName, _validPassword);
		_loginRequest = new LoginRequest();
	}
	
	private void When_the_user_clicks_login_button()
	{
		_loginResult = _loginService.Login(_loginRequest);
	}

	private void Then_the_login_operation_should_be_successful()
	{
		Assert.That(_loginResult.IsSuccessful, Is.True);
	}

	/* other step definitions */
}
```

Please note that the project contains set of templates that can be used with Visual Studio to create Feature tests.
Please check [Templates](https://github.com/Suremaker/LightBDD/tree/master/templates) folder for details how to install them.

Please also note that **LightBDD** supports various step method signatures, which are described in [3. Scenario Steps Definition](03-Scenario-Steps-Definition) section.

### Test running:
**LightBDD** bases on underlying test framework ([NUnit](http://www.nunit.org/) / ~~[MbUnit](https://code.google.com/p/mb-unit/)~~ / [MsTest](http://msdn.microsoft.com/en-us/library/ms243147) / [xUnit](http://xunit.github.io/)), so the tests can be run in the same way as regular unit tests.

During run, the test progress will be printed on console, like:
```
Fi=000,Fa=000,Pe=001 #  1> SCENARIO: [Ticket-1] Successful login
Fi=000,Fa=000,Pe=001 #  1>   STEP 1/6: GIVEN the user is about to login...
Fi=000,Fa=000,Pe=001 #  1>   STEP 1/6: GIVEN the user is about to login (Passed after 2ms)
Fi=000,Fa=000,Pe=001 #  1>   STEP 2/6: AND the user entered valid login...
Fi=000,Fa=000,Pe=001 #  1>   STEP 2/6: AND the user entered valid login (Passed after <1ms)
Fi=000,Fa=000,Pe=001 #  1>   STEP 3/6: AND the user entered valid password...
Fi=000,Fa=000,Pe=001 #  1>   STEP 3/6: AND the user entered valid password (Passed after <1ms)
Fi=000,Fa=000,Pe=001 #  1>   STEP 4/6: WHEN the user clicks login button...
Fi=000,Fa=000,Pe=001 #  1>   STEP 4/6: WHEN the user clicks login button (Passed after 125ms)
Fi=000,Fa=000,Pe=001 #  1>   STEP 5/6: THEN the login operation should be successful...
Fi=000,Fa=000,Pe=001 #  1>   STEP 5/6: THEN the login operation should be successful (Passed after 4ms)
Fi=000,Fa=000,Pe=001 #  1>   STEP 6/6: AND a welcome message containing user name should be returned...
Fi=000,Fa=000,Pe=001 #  1>   STEP 6/6: AND a welcome message containing user name should be returned (Passed after 9ms)
Fi=001,Fa=000,Pe=000 #  1>   SCENARIO RESULT: Passed after 164ms
```

After all tests are finished, *Reports\FeaturesReport.xml* and *Reports\FeaturesReport.html* will be created in project output folder with scenario execution details.

![](https://raw.githubusercontent.com/wiki/Suremaker/LightBDD/images/scenario_report.png)

To see the full HTML report, please take a look ([here](http://htmlpreview.github.com/?https://github.com/Suremaker/LightBDD/blob/master/examples/ExampleReports/FeaturesReport.html)).
To see the full XML report, please take a look ([here](https://github.com/Suremaker/LightBDD/blob/master/examples/ExampleReports/FeaturesReport.xml)).

Please note that while creating *FeaturesReport.xml* and *FeaturesReport.html* is default behavior, it can be customized in LightBDDScope setup - please see [6. Generating Reports](06-Generating-Reports) section for details.

_Continue reading: [2. Tests structure and conventions](02-Tests-structure-and-conventions)_