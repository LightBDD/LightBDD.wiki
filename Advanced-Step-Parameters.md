* [Inline Verifiable Parameters](#inline-verifiable-parameters)
    * [Verifiable class usage example](#verifiable-class-usage-example)
    * [Verifiable class and Expect.To expressions](#verifiable-class-and-expectto-expressions)
* [InputTable](#inputtable)
* [VerifiableDataTable](#verifiabledatatable)
* [TableValidator](#tablevalidator)

## Inline Verifiable Parameters

LightBDD 2.4.0 introduced `Verifiable<T>` (`LightBDD.Framework.Parameters` namespace) that, when used as step method parameter, allows to:
* perform verification of all step parameters before failing the step,
* report parameter validation failure in the step name, rather than in the summary block,
* highlight verification success/failure in HTML reports in different colors. 

### Verifiable class usage example
Let's consider following scenario:

```c#
Runner.RunScenario(
  _ => Given_a_user_with_id_name_surname_and_email(124, "Joe", "Johnson","jj@gmail.com"),
  _ => When_I_request_user_details_for_id(124),
  _ => Then_I_should_receive_user_with_id_name_surname_and_email(124, "Joe", "Johnson","jj@gmail.com")
);
```

Before LightBDD 2.4.0, the then step had to be implemented as follows:
```c#
private void Then_I_should_receive_user_with_id_name_surname_and_email(
    int id, string name, string surname, string email)
{
    Assert.Equal(id, _receivedUser.Id);
    Assert.Equal(name, _receivedUser.Name);
    Assert.Equal(surname, _receivedUser.Surname);
    Assert.Equal(email, _receivedUser.Email);
}
```
... where any of the assertion failure were stopping step execution, giving no information about other assertions:
```
SCENARIO: Retrieving user details
  STEP 1/3: GIVEN a user with id "124" name "Joe" surname "Johnson" and email "jj@gmail.com"...
  STEP 1/3: GIVEN a user with id "124" name "Joe" surname "Johnson" and email "jj@gmail.com" (Passed after 11ms)
  STEP 2/3: WHEN I request user details for id "124"...
  STEP 2/3: WHEN I request user details for id "124" (Passed after <1ms)
  STEP 3/3: THEN I should receive user with id "124" name "Joe" surname "Johnson" and email "jj@gmail.com"...
  STEP 3/3: THEN I should receive user with id "124" name "Joe" surname "Johnson" and email "jj@gmail.com" (Failed after 12ms)
  SCENARIO RESULT: Failed after 119ms
    Step 3: Xunit.Sdk.EqualException : Assert.Equal() Failure
    	           ↓ (pos 1)
    	Expected: Joe
    	Actual:   JOE
    	           ↑ (pos 1)
    	at Demo.Tests.User_management.Then_I_should_receive_user_with_id_name_surname_and_email(Int32 id, String name, String surname, String email)
    	at lambda_method(Closure , NoContext , Object[] )
```

With `Verifiable<T>`, it is possible to implement that step as follows:
```c#
void Then_I_should_receive_user_with_id_name_surname_and_email(
    Verifiable<int> id, Verifiable<string> name, 
    Verifiable<string> surname, Verifiable<string> email)
{
    id.SetActual(_receivedUser.Id);
    name.SetActual(_receivedUser.Name);
    surname.SetActual(_receivedUser.Surname);
    email.SetActual(_receivedUser.Email);
}
```

When executed, the `SetActual()` methods will perform the comparison against the expectations, however they will not throw in case of failure, allowing whole step to execute.
The verification outcomes will be captured by LightBDD after step finish where any failures (including situation where `SetActual()` has not been called at all) will:
* make step to fail,
* get included in-line in step name,
* get included in step error details.

Below, there are sample progress messages and report:
```
SCENARIO: Retrieving user details
  STEP 1/3: GIVEN a user with id "124" name "Joe" surname "Johnson" and email "jj@gmail.com"...
  STEP 1/3: GIVEN a user with id "124" name "Joe" surname "Johnson" and email "jj@gmail.com" (Passed after 12ms)
  STEP 2/3: WHEN I request user details for id "124"...
  STEP 2/3: WHEN I request user details for id "124" (Passed after <1ms)
  STEP 3/3: THEN I should receive user with id "expected: equals '124'" name "expected: equals 'Joe'" surname "expected: equals 'Johnson'" and email "expected: equals 'jj@gmail.com'"...
  STEP 3/3: THEN I should receive user with id "124" name "expected: equals 'Joe', but got: 'JOE'" surname "expected: equals 'Johnson', but got: 'JOHNSON'" and email "jj@gmail.com" (Failed after 8ms)
  SCENARIO RESULT: Failed after 142ms
    Step 3: System.InvalidOperationException : Parameter 'name' verification failed: expected: equals 'Joe', but got: 'JOE'
    	Parameter 'surname' verification failed: expected: equals 'Johnson', but got: 'JOHNSON'
    	at LightBDD.Core.Execution.Implementation.RunnableStep.VerifyParameters()
    	at LightBDD.Core.Execution.Implementation.RunnableStep.<InvokeStepMethodAsync>d__29.MoveNext()
```
[[images/advanced-steps-parameters-verifiable1.png]]
_Please note here that even though the name and surname verification failed, the email has been successfully verified and this fact was reported._

### Verifiable class and Expect.To expressions

The above example based on fact that the `Verifiable<T>` class has an implicit operator, allowing to initialize it with `T` value, i.e.: `Verifiable<int> myVerifiable = 5;`

Such assignment will make a verifiable instance expecting actual value to be equal `5`.

While it is handy for most of the cases, the LightBDD 2.4.0 got implemented a set of expressions allowing to make more complex expectations with the usage of `Expect.To.***` expressions (from `LightBDD.Framework.Expectations` namespace).

Let's see following example:

```c#
Runner.RunScenario(
    _ => Given_a_user_with_id_name_surname_and_email(124, "Joe", "Johnson", "jj@gmail.com"),
    _ => When_I_request_user_details_for_id(124),
    _ => Then_I_should_receive_user_with_id_name_surname_and_email(124,
        Expect.To.BeLikeIgnoreCase("Joe"),
        Expect.To.Not.BeEmpty<string>(),
        Expect.To.MatchIgnoreCase("[a-z]+@([a-z]+)(\\.[a-z]+)+")));
```
and the outcome:
```
SCENARIO: Retrieving user details
  STEP 1/3: GIVEN a user with id "124" name "Joe" surname "Johnson" and email "jj@gmail.com"...
  STEP 1/3: GIVEN a user with id "124" name "Joe" surname "Johnson" and email "jj@gmail.com" (Passed after 15ms)
  STEP 2/3: WHEN I request user details for id "124"...
  STEP 2/3: WHEN I request user details for id "124" (Passed after <1ms)
  STEP 3/3: THEN I should receive user with id "expected: equals '124'" name "expected: like 'Joe' ignore case" surname "expected: not empty" and email "expected: matches '[a-z]+@([a-z]+)(\.[a-z]+)+' ignore case"...
  STEP 3/3: THEN I should receive user with id "124" name "JOE" surname "JOHNSON" and email "jj@gmail.com" (Passed after 39ms)
  SCENARIO RESULT: Passed after 151ms
```

## InputTable
TBD
## VerifiableDataTable
TBD
## TableValidator
TBD

_Continue reading: [Expectation Expressions](Expectation-Expressions)_