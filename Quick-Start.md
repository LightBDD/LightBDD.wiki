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
	[Test]
	[Label("Ticket-1")]
	public void Successful_login() //scenario name
	{
		Runner.RunScenario(

			Given_user_is_about_to_login, //scenario steps
			Given_user_entered_valid_login,
			Given_user_entered_valid_password,
			When_user_clicked_login_button,
			Then_login_is_successful,
			Then_welcome_message_is_returned_containing_user_name);
	}
}
```

The second part contains:
* implementation of all step methods
* set up / tear down methods
* inheritance of FeatureFixture base class (it is strongly recommended, however it is possible also to not have it - please see 5. [Feature Fixture](Feature-Fixture) section).

```c#
public partial class Login_feature : FeatureFixture
{
	/* scenario data */
	/* set up / tear down methods */

	private void Given_user_is_about_to_login()
	{
		_loginService = new LoginService();
		_loginService.AddUser(_validUserName, _validPassword);
		_loginRequest = new LoginRequest();
	}
	
	private void When_user_clicked_login_button()
	{
		_loginResult = _loginService.Login(_loginRequest);
	}

	private void Then_login_is_successful()
	{
		Assert.That(_loginResult.IsSuccessful, Is.True);
	}

	/* other step definitions */
}
```

Please note that project contains set of templates that can be used with Visual Studio to create Feature tests.
Please check [Templates](https://github.com/Suremaker/LightBDD/tree/master/Templates) folder for details how to install them.

### Test running:
**LightBDD** bases on [NUnit](http://www.nunit.org/), so the tests can be run in the same way as regular NUnit tests.

During run, the test progress would be printed on console, like:
```
FEATURE: [Story-1] Login feature
  In order to access personal data
  As an user
  I want to login into system

SCENARIO: [Ticket-1] Successful login
  STEP 1/6: Given user is about to login
  STEP 2/6: Given user entered valid login
  STEP 3/6: Given user entered valid password
  STEP 4/6: When user clicked login button
  STEP 5/6: Then login is successful
  STEP 6/6: Then welcome message is returned containing user name
  SCENARIO RESULT: Passed
```

After all tests are finished, *FeaturesSummary.xml* would be created in project bin folder with xml summary like:
```xml
<?xml version="1.0" encoding="utf-8"?>
<TestResults>  
  <Feature Name="Login feature" Label="Story-1">
    <Description>In order to access personal data
As an user
I want to login into system</Description>
    <Scenario Status="Passed" Name="Successful login" Label="Ticket-1">
      <Step Status="Passed" Number="1" Name="Given user is about to login" />
      <Step Status="Passed" Number="2" Name="Given user entered valid login" />
      <Step Status="Passed" Number="3" Name="Given user entered valid password" />
      <Step Status="Passed" Number="4" Name="When user clicked login button" />
      <Step Status="Passed" Number="5" Name="Then login is successful" />
      <Step Status="Passed" Number="6" Name="Then welcome message is returned containing user name" />
    </Scenario>    
  </Feature>
</TestResults>
```
Please note that while creation of *FeaturesSummary.xml* is default behavior, it can be customized in app.config file or code.

_Continue reading: 2. [Tests structure and conventions](Tests-structure-and-conventions)_