* [Inline Verifiable Parameters](#inline-verifiable-parameters)
  * [Verifiable class characteristics](#verifiable-class-characteristics)
  * [Verifiable class usage example](#verifiable-class-usage-example)
  * [Verifiable class and Expect.To expressions](#verifiable-class-and-expectto-expressions)
* [Tabular parameters](#tabular-parameters)
  * [InputTable](#inputtable)
  * [VerifiableDataTable](#verifiabledatatable)
  * [TableValidator](#tablevalidator)
  * [Configuring table columns](#configuring-table-columns)

## Inline Verifiable Parameters

LightBDD 2.4.0 introduced `Verifiable<T>` (`LightBDD.Framework.Parameters` namespace) that, when used as step method parameter, allows to:
* perform verification of all step parameters before failing the step,
* report parameter validation failure in the step name, rather than in the summary block,
* highlight verification success/failure in HTML reports in different colors. 

### Verifiable class characteristics

The `Verifiable<T>` class represents a verifiable expectation of type `T` that has to be fulfilled by actual value passed to the instance within the step method body.

**Instantiation**

The class bases on [expectation expressions](Expectation-Expressions) and it can be instantiated in following ways:
* from `T` value by using implicit operator, e.g. `Verifiable<int> verifiable = 5;`, which is an equivalent of `Verifiable<int> verifiable = new Verifiable<int>(Expect.To.Equal(5));`,
* from `Expectation<T>` by using implicit operator, e.g. `Verifiable<int> lessThan5 = Expect.To.BeLessThan(5);`,
* from `IExpectation<T>` by using `ToVerifiable()` method, e.g. `var lessThan5 = Expect.To.BeLessThan(5).ToVerifiable()`,
* via constructor from `IExpectation<T>`, e.g. `var notEmpty = new Verifiable<string>(Expect.To.Not.BeEmpty())`.

The `Expectation` property allows to retrieve the expectation of the verifiable instance.

**Setting actual value**

The instance of `Verifiable<T>` offers a following set of methods allowing to set the actual value that should fulfil the expectations:
* `Verifiable<T> SetActual(T value)` - just sets the `value` as actual one,
* `Verifiable<T> SetActual(Func<T> valueFn)` - evaluates the `valueFn` and sets the actual value, but also captures the exception if `valueFn` throws any, where the method itself will return without re-throw,
* `Task<Verifiable<T>> SetActualAsync(Func<Task<T>> valueFn)` - asynchronously evaluates the `valueFn` and sets the actual value; like method above, it also captures exceptions thrown by `valueFn`.

When any of `SetActual*` method is called, the actual value is verified against the expectation and the `Status` property is updated to reflect the outcome.  
None of the above methods throws exceptions, no matter of validation outcome, except the situation when they are called more than once, as `Verifiable<T>` actual value can only be set **once**. Any attempt to set it multiple times will fail with `InvalidOperationException` being thrown.

**Retrieving actual value**

The `Verifiable<T>` allows to retrieve the actual value by calling `GetActual()` method, where:
* actual value will be returned if one has been set,
* `InvalidOperationException` will be thrown if no actual value has been set yet (i.e. when `Status == ParameterVerificationStatus.NotProvided`),
* original exception of `valueFn` will be re-thrown if one occurred within `SetActual*` method.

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

While it is handy for most of the cases, the LightBDD 2.4.0 got implemented a set of expressions allowing to make more complex expectations with the usage of `Expect.To.***` expressions (described on [expectation expressions](Expectation-Expressions) wiki page).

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

## Tabular parameters

LightBDD 2.4.0 has introduced tabular parameters support, offering ways of passing as well as verifying more complex, tabular data.

### InputTable

The `InputTable<TRow>` allows to pass a tabular collection of `TRow` rows to a step method, where the table content will be included in progress notification and in the reports.

As the `InputTable<TRow>` implements `IReadOnlyList<TRow>` interface, it can be used as a normal list to work with its items.

**Instantiation**

The `InputTable<TRow>` can be instantiated in following way:
* with `Table.For()` method accepting array of `TRow` items e.g. `Table.For(new User(1, "Bob"), new User(2, "Jenny"), new User(3, "John"))` and optionally allowing to configure displayed columns,
* with `ToTable()` extension method executed on any `IEnumerable<T>`, e.g. `list.Where(x => x.Name != "Bob").ToTable()` and optionally allowing to configure displayed columns,
* with `ToTable()` extension method executed on `IReadOnlyDictionary<TKey, TValue>`, e.g. `dictionary.ToTable()`, where created table will include `Key` column as well as columns inferred from `TValue` type.

To learn about supported `TRow` types, inferring and configuring columns, please read [Configuring table columns](#configuring-table-columns) section.

**Example usage**

```c#
class User
{
    public User(int id, string name, string surname, string email)
    {
        Id = id;
        Name = name;
        Surname = surname;
        Email = email;
    }
    public int Id { get; }
    public string Name { get; }
    public string Surname { get; }
    public string Email { get; }
}

/* ... */

[Scenario]
public void Retrieving_user_details()
{
    Runner.RunScenario(

        _ => Given_users(Table.For(
            new User(1, "Joe", "Andersen", "jj@foo.com"),
            new User(2, "Henry", "Hansen", "henry123@foo.com"),
            new User(3, "Marry", "Davis", "ma31@bar.com"),
            new User(4, "Monica", "Larsen", "monsmi22@bar.com"))),

        /* ... */);
}

// Implementation
private InputTable<User> _users;

private void Given_users(InputTable<User> users)
{
    _users = users;
}
```

```
SCENARIO: Retrieving user details
  STEP 1/3: GIVEN users "<table>"...
  STEP 1/3: GIVEN users "<table>" (Passed after 14ms)
    users:
    +----------------+--+------+--------+
    |Email           |Id|Name  |Surname |
    +----------------+--+------+--------+
    |jj@foo.com      |1 |Joe   |Andersen|
    |henry123@foo.com|2 |Henry |Hansen  |
    |ma31@bar.com    |3 |Marry |Davis   |
    |monsmi22@bar.com|4 |Monica|Larsen  |
    +----------------+--+------+--------+
  STEP 2/3: WHEN ...
```
[[images/advanced-steps-parameters-inputtable.png]]

### VerifiableDataTable
TBD
### TableValidator
TBD
### Configuring table columns

_Continue reading: [Expectation Expressions](Expectation-Expressions)_