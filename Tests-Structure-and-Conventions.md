Page version: **2.x** / [1.x](Tests-Structure-and-Conventions-(v1.x))

### Test classes structure

**LightBDD** is originally based on the [NUnit](http://www.nunit.org/) framework which makes it very easy to adopt.


#### TestFixture class

TestFixture classes are treated as **Features**, where:

Code|Meaning|Notes
-----|---------|------
class name | feature name |preferred method names with underscores
class level **[FeatureDescription]** attribute, NUnit **[Description]** attribute | feature description (narration) |  optional, [FeatureDescription] precedes implementation specific attributes 
class level **[Label]** attribute | can be used to correlate feature with *ticket number* | optional, multiple allowed
class level **[ScenarioCategory]** attribute, NUnit **[Category]** attribute, MsTest **[TestCategory]** attribute | associates all feature scenarios with a *logical group* like *business epic* | optional, multiple allowed, attribute type mixing allowed, equivalent of applying those categories to each test method in class

#### Test method

Test methods are treated as **Scenarios**, where:

Code|Meaning|Notes
-----|---------|------
method level **[Scenario]** attribute | represents method to be scenario| It is equivalent of NUnit [Test], XUnit [Fact]/[Theory], MSTest [TestMethod] attributes, where test runner specific test method attributes are not supported.
method name|scenario name|preferred method names with underscores
method level **[Label]** attribute | can be used to correlate scenario with *ticket number* | optional, multiple allowed
method level **[ScenarioCategory]** attribute, NUnit **[Category]** attribute, MsTest **[TestCategory]** attribute | associates scenario with a *logical group* like *business epic*| optional, multiple allowed, attribute type mixing allowed, scenario would be associated to all categories defined on test method level and class level


#### Test method body

The test method body is a single call to **Runner.RunScenario()** with list of methods to execute in specified order, which are treated as **Steps**, where:

Code|Meaning|Notes
-----|---------|------
method name |step name|preferred method names with underscores

See example below:
```c#
[TestFixture]
[FeatureDescription(
@"In order to access personal data
As an user
I want to login into system")] //feature description
[Label("Story-1")]
[ScenarioCategory("Security")]
public partial class Login_feature //feature name
{
	[Test]
	[Label("Ticket-1")]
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

Please note that LightBDD supports multiple formats of scenario definitions - for more, please see [Scenario Steps Definition](Scenario-Steps-Definition).

### Conventions

**Acceptance tests definition and implementation separation**

An important convention in **LightBDD** is that acceptance tests are divided into two separate files:
* acceptance tests definition part containing easy to read scenarios,
* implementation part containing scenario test implementation.
With it, all tests written with **LightBDD** would be easy to read even by people who are not experts in writing code and to maintain by developers.

**Steps behavior**

Steps behavior is interpreted as follows:
* if all steps exit without exception, the scenario finishes with **passed** status,
* if a given step has **Assert.Ignore()** (NUnit) or **Assert.Inconclusive()** (NUnit/MsTest) or **StepExecution.Current.IgnoreScenario()** (xUnit), other steps are not executed and the scenario finishes with **ignored** status,
* if a given step throws any exception, other steps are not executed and scenario finishes with **failed** status,

Steps can also finish with **bypassed** status if **StepExecution.Current.Bypass()** method is called. Such steps however would not stop scenario execution. The scenario result would be as follows:
* if all others steps are passed/bypassed, the test would be reported as passed in testing framework, but LightBDD would report it as **bypassed**,
* if any consecutive step would be ignored or failed, the entire scenario would finish in a way described above.

A table below shows steps behavior. A first matching row would correspond to overall scenario status.

Trigger|Step result|Scenario behavior|Test result|Scenario result
-------|-----------|-----------------|-----------|---------------
Assert.Fail() / exception|Failed|Stop|Failed|Failed
Assert.Ignore() / Assert.Inconclusive() / StepExecution.Current.IgnoreScenario()|Ignored|Stop|Ignored / Skipped / Inconclusive|Ignored
StepExecution.Current.Bypass()|Bypassed|Continue|Passed|Bypassed
no exceptions|Passed|Continue|Passed|Passed

_Note: please note that applying `[Ignore]` attribute on scenario method will effect with test being ignored in the test framework, but it will not appear in the report as `Runner.RunScenario()` would be never executed._

**Naming convention**

The **naming convention** for all names used by **LightBDD** is that the `_` character is replaced with *white space* - for more details see [DefaultNameFormatter](https://github.com/LightBDD/LightBDD/blob/master/src/LightBDD.Framework/Formatting/DefaultNameFormatter.cs) class.

**Partial classes and private step methods**

It is suggested to use partial classes and private step methods over other ways of separating test definition and it's implementation, because it simplifies tests maintenance in future. If after requirements change some of steps become not used any more, VisualStudio (or Resharper) will help developers with keeping test code clean, by indicating unused methods.

_Continue reading: [Scenario Steps Definition](Scenario-Steps-Definition)_