### LightBDD 2.2.0

#### 1. Capturing scenario parameters

The `LightBDD.NUnit3`, `LightBDD.XUnit2` and `LightBDD.MsTest2` integrations captures now scenario method parameters, including them in execution progress as well as in reports. The parameters are formatted in exactly same way as in step methods.

Example code:
```c#
[Scenario]
[TestCase(2, 3)]
[TestCase(3, -2)]
public void Adding_X_to_Y(int x, int y)
{
    Runner.RunScenario(
        _ => Given_a_calculator(),
        _ => When_I_add_X_to_Y(x, y),
        _ => Then_the_result_should_be_Z(x + y));
}
```

Example output:
```
SCENARIO: Adding "2" to "3"
  STEP 1/3: GIVEN a calculator...
  STEP 1/3: GIVEN a calculator (Passed after 11ms)
  STEP 2/3: WHEN I add "2" to "3"...
  STEP 2/3: WHEN I add "2" to "3" (Passed after <1ms)
  STEP 3/3: THEN the result should be "5"...
  STEP 3/3: THEN the result should be "5" (Passed after <1ms)
  SCENARIO RESULT: Passed after 92ms

SCENARIO: Adding "3" to "-2"
  STEP 1/3: GIVEN a calculator...
  STEP 1/3: GIVEN a calculator (Passed after <1ms)
  STEP 2/3: WHEN I add "3" to "-2"...
  STEP 2/3: WHEN I add "3" to "-2" (Passed after <1ms)
  STEP 3/3: THEN the result should be "1"...
  STEP 3/3: THEN the result should be "1" (Passed after <1ms)
  SCENARIO RESULT: Passed after 9ms
```

#### 2. Composite steps

It is now possible to define composite steps that are made of other steps. When composite step is executed, all sub-steps are executed in declaration order making parent step passing if all are successful.  
The sub-steps would be included in progress notification as well as in final execution reports, where step number would be consist of step number in composite step, prefixed by parent step number.    
It is possible to make multiple level composite steps i.e. use composite step as a sub-step of higher level composite step.

To define a composite step, the step method has to return either `CompositeStep` or `Task<CompositeStep>` type.  
The composite step return value should be created in following way: `CompositeStep.DefineNew().AddSteps(...).Build()`.

The composite steps can be then used to describe scenarios in the same way as regular steps:
* the [Extended scenario](Scenario-Steps-Definition#extended-scenarios) syntax fully supports composite steps,
* the [Basic scenario](Scenario-Steps-Definition#basic-scenarios) syntax supports composite steps only if `RunScenarioAsync` method is used due to fact that others will not accept non-void steps.

Example usage:
```c#
private async Task<CompositeStep> Given_customer_is_logged_in()
{
    return CompositeStep.DefineNew()
        .AddSteps(
            Given_the_user_is_about_to_login,
            Given_the_user_entered_valid_login,
            Given_the_user_entered_valid_password,
            When_the_user_clicks_login_button,
            Then_the_login_operation_should_be_successful)
        .Build();
}

[Scenario]
public async Task Ordering_products()
{
    await Runner.RunScenarioAsync(
        Given_customer_is_logged_in,
        When_customer_adds_products_to_basket,
        When_customer_pays_for_products_in_basket,
        Then_customer_should_receive_order_email);
}
```

Example output:
```
SCENARIO: Ordering products
  STEP 1/4: GIVEN customer is logged in...
  STEP 1.1/1.5: GIVEN the user is about to login...
  STEP 1.1/1.5: GIVEN the user is about to login (Passed after 1ms)
  STEP 1.2/1.5: AND the user entered valid login...
  STEP 1.2/1.5: AND the user entered valid login (Passed after <1ms)
  STEP 1.3/1.5: AND the user entered valid password...
  STEP 1.3/1.5: AND the user entered valid password (Passed after <1ms)
  STEP 1.4/1.5: WHEN the user clicks login button...
  STEP 1.4/1.5: WHEN the user clicks login button (Passed after 144ms)
  STEP 1.5/1.5: THEN the login operation should be successful...
  STEP 1.5/1.5: THEN the login operation should be successful (Passed after <1ms)
  STEP 1/4: GIVEN customer is logged in (Passed after 196ms)
  STEP 2/4: WHEN customer adds products to basket...
```

Finally, it is possible to specify context instance that would be shared between all sub-steps within the composite by using `WithContext()` method: `CompositeStep.DefineNew().WithContext(...).AddSteps(...).Build()`

_Note: The `CompositeStep.DefineNew()...Build()` does not execute sub-steps but just creates a definition of the composite. The specified sub-steps are executed by the engine just after parent step method returns. It may sound a bit confusing but allows to predefine composite steps and reuse them in various steps as well as properly build a step hierarchy to render progress and report._

#### 3. Relaxed rules about step lambda parameter names

Since this version, all single character lambda parameter names would be ignored from rendering in step names (while in previous versions only `_` was treated as special name to be ignored).

Any other lambda parameter names would be still used to render as step types (as described in [Scenario Steps Definition](Scenario-Steps-Definition#extended-scenarios) wiki page).

To visualize the change, the following scenario:
```c#
await Runner.RunScenarioAsync(
    x => Given_customer_has_some_products_in_basket(),
    x => Given_customer_has_enough_money_to_pay_for_products(),
    x => When_customer_requests_to_pay(),
    x => Then_payment_should_be_successful());
```

would render as:
```
STEP 1/4: GIVEN customer has some products in basket...
STEP 1/4: GIVEN customer has some products in basket (Passed after 129ms)
STEP 2/4: AND customer has enough money to pay for products...
STEP 2/4: AND customer has enough money to pay for products (Passed after 127ms)
STEP 3/4: WHEN customer requests to pay...
STEP 3/4: WHEN customer requests to pay (Passed after 145ms)
STEP 4/4: THEN payment should be successful...
STEP 4/4: THEN payment should be successful (Passed after 159ms)
```

It is possible to revert this behaviour to one from previous version of LightBDD in [LightBDD Configuration](LightBDD-Configuration) by using `UpdateUseLambdaNameAsStepType()` method:

```c#
configuration
    .StepTypeConfiguration()
    .UpdateUseLambdaNameAsStepType(name => name != "_");
```

#### 4. Better async support

The methods such as `Runner.RunScenarioAsync()` or `Runner.RunScenarioActionsAsync()` are now explicitly async which makes compiler suggesting that they should be awaited.

#### 5. More detailed failure reasons

The step and scenario failure reasons are more detailed now and includes step number, exception type, inner exception(s) as well as simplified call stack (up to 4 stack frames):
```
Step 4: NUnit.Framework.AssertionException :   Login should succeeded
      Expected: True
      But was:  False
    
    at NUnit.Framework.Assert.ReportFailure(String message)
    at NUnit.Framework.Assert.That[TActual](TActual actual, IResolveConstraint expression, String message, Object[] args)
    at LightBDD.Example.AcceptanceTests.NUnit3.Features.Login_feature.Then_the_login_operation_should_be_successful() in d:\dev\LightBDD\examples\LightBDD.Example.AcceptanceTests.NUnit3\Features\Login_feature.Steps.cs:line 58
    at LightBDD.Framework.Scenarios.Basic.Implementation.BasicStepCompiler.StepExecutor.Execute(Object context, Object[] args)
```

It is possible now to control how exception details are captured by using `UpdateExceptionDetailsFormatter()` in [LightBDD Configuration](LightBDD-Configuration): 
```c#
configuration
    .ExceptionHandlingConfiguration()
    .UpdateExceptionDetailsFormatter(ex => ex.Message)
```

#### 6. VSIX templates for Visual Studio 2017

The [VSIX item templates](https://marketplace.visualstudio.com/items?itemName=Suremaker.LightBDDforVisualStudio) have been updated to support Visual Studio 2017 including old-style and new-style csprojs (desktop, .NET Core and .NET Standard projects).