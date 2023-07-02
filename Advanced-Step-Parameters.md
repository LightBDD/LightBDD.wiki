Page version: **3.x** / [2.x](Advanced-Step-Parameters-(v2.x))

* [Inline Verifiable Parameters](#inline-verifiable-parameters)
  * [Verifiable class characteristics](#verifiable-class-characteristics)
  * [Verifiable class usage example](#verifiable-class-usage-example)
  * [Verifiable class and Expect.To expressions](#verifiable-class-and-expectto-expressions)
* [Tabular parameters](#tabular-parameters)
  * [InputTable](#inputtable)
  * [VerifiableDataTable](#verifiabledatatable)
  * [TableValidator](#tablevalidator)
  * [Building tables](#building-tables)
    * [Inferring table columns](#inferring-table-columns)
    * [Customizing table columns](#customizing-table-columns)
* [Tree-hierarchy parameters](#tree-hierarchy-parameters)
  * [InputTree](#inputtree)
    * [Input Tree Options](#input-tree-options)
  * [VerifiableTree](#verifiabletree)
    * [Tree.ExpectStrictMatch](#treeexpectstrictmatch)
    * [Tree.ExpectEquivalent](#treeexpectequivalent)
    * [Tree.ExpectAtLeastContaining](#treeexpectatleastcontaining)
    * [Tree.ExpectContaining](#treeexpectcontaining)
  * [Object Tree Mapping](#object-tree-mapping)

## Inline Verifiable Parameters

LightBDD offers `Verifiable<T>` (`LightBDD.Framework.Parameters` namespace) that, when used as a step method parameter, allows to:
* perform verification of all step parameters before failing the step,
* report parameter validation failure in the step name, rather than in the summary block,
* highlight verification success/failure in HTML reports in different colors. 

### Verifiable class characteristics

The `Verifiable<T>` class represents a verifiable expectation of type `T` that has to be fulfilled by the actual value passed to the instance within the step method body.

**Instantiation**

The class bases on [expectation expressions](Expectation-Expressions) and it can be instantiated in following ways:
* from `T` value by using implicit operator, e.g. `Verifiable<int> verifiable = 5;`, which is an equivalent of `Verifiable<int> verifiable = new Verifiable<int>(Expect.To.Equal(5));`,
* from `Expectation<T>` by using implicit operator, e.g. `Verifiable<int> lessThan5 = Expect.To.BeLessThan(5);`,
* from `IExpectation<T>` by using `ToVerifiable()` method, e.g. `var lessThan5 = Expect.To.BeLessThan(5).ToVerifiable()`,
* via constructor from `IExpectation<T>`, e.g. `var notEmpty = new Verifiable<string>(Expect.To.Not.BeEmpty())`.

The `Expectation` property allows retrieving the expectation of the verifiable instance.

**Setting actual value**

The instance of `Verifiable<T>` offers a following set of methods allowing to set the actual value that should fulfil the expectations:
* `Verifiable<T> SetActual(T value)` - just sets the `value` as actual one,
* `Verifiable<T> SetActual(Func<T> valueFn)` - evaluates the `valueFn` and sets the actual value, but also captures the exception if `valueFn` throws any, where the method itself will return without re-throw,
* `Task<Verifiable<T>> SetActualAsync(Func<Task<T>> valueFn)` - asynchronously evaluates the `valueFn` and sets the actual value; like method above, it also captures exceptions thrown by `valueFn`.

When any of the `SetActual*` method is called, the actual value is verified against the expectation and the `Status` property is updated to reflect the outcome.  
None of the above methods throw exceptions, no matter of validation outcome, except the situation when they are called more than once, as `Verifiable<T>` actual value can only be set **once**. Any attempt to set it multiple times will fail with `InvalidOperationException` being thrown.

**Retrieving actual value**

The `Verifiable<T>` allows to retrieve the actual value by calling `GetActual()` method, where:
* actual value will be returned if one has been set,
* `InvalidOperationException` will be thrown if no actual value has been set yet (i.e. when `Status == ParameterVerificationStatus.NotProvided`),
* original exception of `valueFn` will be re-thrown if one occurred within `SetActual*` method.

### Verifiable class usage example
Let's consider the following scenario:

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

When executed, the `SetActual()` methods will perform the comparison against the expectations, however, they will not throw in case of failure, allowing the whole step to execute.
The verification outcomes will be captured by LightBDD after step finish where any failures (including a situation where `SetActual()` has not been called at all) will:
* make the step to fail,
* get included in-line in step name,
* get included in step error details.

Below, there are sample progress messages and report:
```
SCENARIO: Retrieving user details
  STEP 1/3: GIVEN a user with id "124" name "Joe" surname "Johnson" and email "jj@gmail.com"...
  STEP 1/3: GIVEN a user with id "124" name "Joe" surname "Johnson" and email "jj@gmail.com" (Passed after 4ms)
  STEP 2/3: WHEN I request user details for id "124"...
  STEP 2/3: WHEN I request user details for id "124" (Passed after <1ms)
  STEP 3/3: THEN I should receive user with id "expected: equals '124'" name "expected: equals 'Joe'" surname "expected: equals 'Johnson'" and email "expected: equals 'jj@gmail.com'"...
  STEP 3/3: THEN I should receive user with id "124" name "expected: equals 'Joe', but got: 'JOE'" surname "expected: equals 'Johnson', but got: 'JOHNSON'" and email "jj@gmail.com" (Failed after 30ms)
  SCENARIO RESULT: Failed after 60ms
    Step 3: System.InvalidOperationException : Parameter 'name' verification failed: expected: equals 'Joe', but got: 'JOE'
    	Parameter 'surname' verification failed: expected: equals 'Johnson', but got: 'JOHNSON'
    	at LightBDD.Core.Execution.Implementation.RunnableStep.VerifyParameterResults() in D:\dev\LightBDD\src\LightBDD.Core\Execution\Implementation\RunnableStep.cs:line 174
    	at LightBDD.Core.Execution.Implementation.RunnableStep.RunStepAsync() in D:\dev\LightBDD\src\LightBDD.Core\Execution\Implementation\RunnableStep.cs:line 146
```
[[images/advanced-steps-parameters-verifiable1_v370.png]]
_Please note here that even though the name and surname verification failed, the email has been successfully verified and this fact was reported._

### Verifiable class and Expect.To expressions

The above example based on the fact that the `Verifiable<T>` class has an implicit operator, allowing to initialize it with `T` value, i.e.: `Verifiable<int> myVerifiable = 5;`

Such an assignment will make a verifiable instance expecting the actual value to be equal `5`.

While it is handy for most of the cases, the LightBDD got implemented a set of expressions allowing to make more complex expectations with the usage of `Expect.To.***` expressions (described on [expectation expressions](Expectation-Expressions) wiki page).

Let's see the following example:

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
SCENARIO: Validating user details
  STEP 1/3: GIVEN a user with id "124" name "Joe" surname "Johnson" and email "jj@gmail.com"...
  STEP 1/3: GIVEN a user with id "124" name "Joe" surname "Johnson" and email "jj@gmail.com" (Passed after <1ms)
  STEP 2/3: WHEN I request user details for id "124"...
  STEP 2/3: WHEN I request user details for id "124" (Passed after <1ms)
  STEP 3/3: THEN I should receive user with id "expected: equals '124'" name "expected: like 'Joe' ignore case" surname "expected: not empty" and email "expected: matches '[a-z]+@([a-z]+)(\.[a-z]+)+' ignore case"...
  STEP 3/3: THEN I should receive user with id "124" name "JOE" surname "JOHNSON" and email "jj@gmail.com" (Passed after <1ms)
  SCENARIO RESULT: Passed after 5ms
```

## Tabular parameters

LightBDD offers tabular parameters support, offering ways of passing as well as verifying more complex, tabular data.

### InputTable

The `InputTable<TRow>` (from `LightBDD.Framework.Parameters` namespace) allows us to pass a tabular collection of `TRow` rows to a step method, where the table content will be included in progress notification and the reports.

As the `InputTable<TRow>` implements `IReadOnlyList<TRow>` interface, it can be used as a normal list to work with its items.

**Instantiation**

The `InputTable<TRow>` can be instantiated in following way:
* with `Table.For()` method accepting array of `TRow` items e.g. `Table.For(new User(1, "Bob"), new User(2, "Jenny"), new User(3, "John"))` and optionally allowing to configure displayed columns,
* with `ToTable()` extension method executed on any `IEnumerable<T>`, e.g. `list.Where(x => x.Name != "Bob").ToTable()` and optionally allowing to configure displayed columns,
* with `ToTable()` extension method executed on `IReadOnlyDictionary<TKey, TValue>`, e.g. `dictionary.ToTable()`, where created table will include `Key` column as well as columns inferred from `TValue` type.

To learn about supported `TRow` types, inferring and configuring columns, please read [Building tables](#building-tables) section.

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
SCENARIO: User search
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
[[images/advanced-steps-parameters-inputtable_v370.png]]

### VerifiableDataTable

The `VerifiableDataTable<TRow>` is a mixture of `InputTable<TRow>` and `Verifiable<T>` concepts. It allows defining the expected collection, which will be compared against actual collection provided in the step method body, similarly to the comparison done in `Verifiable<T>`.  
Unlike `Verifiable<T>`, the data comparison is performed here on row level (with the ability to detect matching, surplus,  and missing rows) as well as column level (where each cell comparison is reported separately).  
Similarly to `InputTable<TRow>`, the provided parameter value is presented in tabular format in execution progress notifications and reports.

**Instantiation**

The `VerifiableDataTable<TRow>` can be instantiated in similar way to `InputTable<TRow>`:
* with `Table.ExpectData()` method accepting array of `TRow` items e.g. `Table.ExpectData(new User(1, "Bob"), new User(2, "Jenny"), new User(3, "John"))` and optionally allowing to configure displayed columns,
* with `ToVerifiableDataTable()` extension method executed on any `IEnumerable<T>`, e.g. `list.Where(x => x.Name != "Bob").ToVerifiableDataTable()` and optionally allowing to configure displayed columns,
* with `ToVerifiableDataTable()` extension method executed on `IReadOnlyDictionary<TKey, TValue>`, e.g. `dictionary.ToVerifiableDataTable()`, where created table will include `Key` column as well as columns inferred from `TValue` type.

To learn about supported `TRow` types, inferring and configuring columns, please read [Building tables](#building-tables) section.

**Setting actual value**

The `VerifiableDataTable<TRow>` offers a set of `SetActual()` methods to specify actual value:
* `void SetActual(IEnumerable<TRow> actualRows)` - it sets the `actualRows` and matches them against the expected rows using matching logic described below;
* `Task SetActualAsync(Func<Task<IEnumerable<TRow>>> actualRowsProvider)` - it evaluates `actualRowsProvider` asynchronously to obtain the actual rows then matches them against the expected rows using matching logic described below;
* `void SetActual(Func<TRow, TRow> actualRowLookup)` - it iterates over every expected row and calls `actualRowLookup` function to identify actual row value; This method is useful in scenarios where actual collection is not known, but can be calculated for the expected equivalent;
* `Task SetActualAsync(Func<TRow, Task<TRow>> actualRowLookup)` - this method works exactly the same way as previous one, except fact that `actualRowLookup` is evaluated asynchronously, where evaluation calls are awaited concurrently with `Task.WhenAll()` (which is suitable for longer lookup calls).

Any exceptions occurring during a row or column evaluations are captured and are included in the outcome, but won't cause `SetActual()` method to throw.  
Similarly to `InputTable<TRow>` it is possible to call `SetActual*()` method only once, where any other call will fail with `InvalidOperationException`.

**Row matching**

During matching, the order of expected and actual rows is preserved (items are not sorted).  
For each expected row a first matching actual row is selected:
* the rows will match if all key column values are the same (where hash code is used in comparison),
* if no key columns are present or multiple actual rows matches, the first will be selected,
* the selected row will no longer participate in lookup for other expected rows.

If no matching actual row is found, the row would be marked as `missing`.  
Any not matched actual rows will be marked as `surplus`.

_Please note that `SetActual*()` method using `actualRowLookup` function does not follow this approach, as it is matching rows directly with that lookup function._

**Key columns**

The key columns are used in row matching as well as in displaying tables in the reports/progress.

The `VerifiableDataTable<TRow>` can have 0, 1 or more key columns specified, where it is possible to specify them in 2 ways:
* by creating table with `ToVerifiableDataTable()` extension method executed on `IReadOnlyDictionary<TKey, TValue>`, where `Key` column would have the key flag,
* by selecting key columns during table creation with `Action<IVerifiableDataTableBuilder<TRow>> definitionBuilder` configuration function like as follows:
  ```c#
  Table.ExpectData(
      x => x.WithInferredColumns()
            .WithKey(c => c.Id)
            .WithKey(c => c.Surname),
      new User(1, "Josh", "Andersen", "jj@foo.com"),
      new User(2, "Henry", "Hansen", "henry123@foo.com"))
  ```

**Column validation**

When `VerifiableDataTable<TRow>` is created without any customization, the columns are compared with the standard equality method.

The other comparison method can be selected with `Action<IVerifiableDataTableBuilder<TRow>> definitionBuilder` configuration function:
```c#
Table.ExpectData(
    x => x.WithInferredColumns()
          .WithColumn(c => c.Name, Expect.To.BeLikeIgnoreCase),
          .WithColumn(c => c.Surname, Expect.To.BeLikeIgnoreCase),
    new User(1, "Josh", "Andersen", "jj@foo.com"),
    new User(2, "Henry", "Hansen", "henry123@foo.com"))
```

**Example usage**

```c#
public class User_management : FeatureFixture
{
    [Scenario]
    public void User_search()
    {
        Runner.RunScenario(

            _ => Given_users(Table.For(
                new User(1, "Joe", "Andersen", "jj@foo.com"),
                new User(2, "Henry", "Hansen", "henry123@foo.com"),
                new User(3, "Marry", "Davis", "ma31@bar.com"),
                new User(4, "Monica", "Larsen", "monsmi22@bar.com"))),

            _ => When_I_search_for_users_by_surname_pattern(".*sen"),

            _ => Then_I_should_receive_users(Table.ExpectData(
                new User(1, "Josh", "Andersen", "jj@foo.com"),
                new User(2, "Henry", "Hansen", "henry123@foo.com"))));
    }

    // Implementation
    private InputTable<User> _users;
    private User[] _received;

    private void When_I_search_for_users_by_surname_pattern(string pattern)
    {
        _received = _users.Where(x => Regex.IsMatch(x.Surname, pattern)).ToArray();
    }

    private void Given_users(InputTable<User> users)
    {
        _users = users;
    }

    void Then_I_should_receive_users(VerifiableDataTable<User> users)
    {
        users.SetActual(_received);
    }
}
```
```
SCENARIO: User search
  STEP 1/3: GIVEN users "<$users>"...
  STEP 1/3: GIVEN users "<$users>" (Passed after <1ms)
    users:
    +----------------+--+------+--------+
    |Email           |Id|Name  |Surname |
    +----------------+--+------+--------+
    |jj@foo.com      |1 |Joe   |Andersen|
    |henry123@foo.com|2 |Henry |Hansen  |
    |ma31@bar.com    |3 |Marry |Davis   |
    |monsmi22@bar.com|4 |Monica|Larsen  |
    +----------------+--+------+--------+
  STEP 2/3: WHEN I search for users by surname pattern ".*sen"...
  STEP 2/3: WHEN I search for users by surname pattern ".*sen" (Passed after 5ms)
  STEP 3/3: THEN I should receive users "<$users>"...
  STEP 3/3: THEN I should receive users "<$users>" (Failed after 7ms)
    users:
    +-+-----------------------+--------+-------------+-------------+
    |#|Email                  |Id      |Name         |Surname      |
    +-+-----------------------+--------+-------------+-------------+
    |!|jj@foo.com             |1       |Joe/Josh     |Andersen     |
    |=|henry123@foo.com       |2       |Henry        |Hansen       |
    |+|monsmi22@bar.com/<none>|4/<none>|Monica/<none>|Larsen/<none>|
    +-+-----------------------+--------+-------------+-------------+
  SCENARIO RESULT: Failed after 15ms
    Step 3: System.InvalidOperationException : Parameter 'users' verification failed: [0].Name: expected: equals 'Josh', but got: 'Joe'
    		[2].Email: unexpected value
    		[2].Id: unexpected value
    		[2].Name: unexpected value
    		[2].Surname: unexpected value
    	at LightBDD.Core.Execution.Implementation.RunnableStep.VerifyParameterResults() in D:\dev\LightBDD\src\LightBDD.Core\Execution\Implementation\RunnableStep.cs:line 174
    	at LightBDD.Core.Execution.Implementation.RunnableStep.RunStepAsync() in D:\dev\LightBDD\src\LightBDD.Core\Execution\Implementation\RunnableStep.cs:line 146
```
[[images/advanced-steps-parameters-verifiabledatatable_v370.png]]

### TableValidator

The `TableValidator<TRow>` type allows us to specify general expectations for all actual rows without knowing their number - unlike `VerifiableDataTable<TRow>`, this type does not accept expected collection.

**Initialization**

The `TableValidator<TRow>` is instantiated with `Table.Validate<TRow>()` method accepting the `Action<ITableValidatorBuilder<TRow>> definitionBuilder` parameter that is used to configure expectations for every column:
```c#
Table.Validate<User>(builder => builder
    .WithColumn(x => x.Id, Expect.To.BeGreaterThan(0))
    .WithColumn(x => x.Name, Expect.To.Not.BeEmpty())
    .WithColumn(x => x.Surname, Expect.To.BeLikeIgnoreCase("*sen"))
    .WithColumn(x => x.Email, Expect.To.MatchIgnoreCase("[\\w]+@([a-z]+)(\\.[a-z]+)+"))))
```

**Setting actual value**

The `TableValidator<TRow>` offers a set of `SetActual()` methods to specify actual value:
* `void SetActual(IEnumerable<TRow> actualRows)` - it sets the provided `actualRows`,
* `Task SetActualAsync(Func<Task<IEnumerable<TRow>>> actualRowsProvider)` - it evaluates `actualRowsProvider` asynchronously to obtain the actual rows then sets them.

**Example usage**

```c#
public class User_management : FeatureFixture
{
    [Scenario]
    public void Validating_found_users()
    {
        Runner.RunScenario(

            _ => Given_users(Table.For(
                new User(0, "Joe", "Andersen", "jj@foo.com"),
                new User(2, "Henry", "Hansen", "henry123@foo2.com"),
                new User(3, "Marry", "Davis", "ma31@bar.com"),
                new User(4, "Monica", "Larsen", "monsmi22@bar.com"))),

            _ => When_I_search_for_users_by_surname_pattern(".*sen"),

            _ => Then_I_should_receive_users(Table.Validate<User>(builder => builder
                .WithColumn(x => x.Id, Expect.To.BeGreaterThan(0))
                .WithColumn(x => x.Name, Expect.To.Not.BeEmpty())
                .WithColumn(x => x.Surname, Expect.To.BeLikeIgnoreCase("*sen"))
                .WithColumn(x => x.Email, Expect.To.MatchIgnoreCase("[\\w]+@([a-z]+)(\\.[a-z]+)+")))));
    }

    // Implementation
    private InputTable<User> _users;
    private User[] _received;

    private void When_I_search_for_users_by_surname_pattern(string pattern)
    {
        _received = _users.Where(x => Regex.IsMatch(x.Surname, pattern)).ToArray();
    }

    private void Given_users(InputTable<User> users)
    {
        _users = users;
    }

    void Then_I_should_receive_users(TableValidator<User> users)
    {
        users.SetActual(_received);
    }
}
```
```
SCENARIO: Validating found users
  STEP 1/3: GIVEN users "<$users>"...
  STEP 1/3: GIVEN users "<$users>" (Passed after <1ms)
    users:
    +-----------------+--+------+--------+
    |Email            |Id|Name  |Surname |
    +-----------------+--+------+--------+
    |jj@foo.com       |0 |Joe   |Andersen|
    |henry123@foo2.com|2 |Henry |Hansen  |
    |ma31@bar.com     |3 |Marry |Davis   |
    |monsmi22@bar.com |4 |Monica|Larsen  |
    +-----------------+--+------+--------+
  STEP 2/3: WHEN I search for users by surname pattern ".*sen"...
  STEP 2/3: WHEN I search for users by surname pattern ".*sen" (Passed after <1ms)
  STEP 3/3: THEN I should receive users "<$users>"...
  STEP 3/3: THEN I should receive users "<$users>" (Failed after 4ms)
    users:
    +-+------------------+------+--------+-----------------------------------------------------------------+
    |#|Id                |Name  |Surname |Email                                                            |
    +-+------------------+------+--------+-----------------------------------------------------------------+
    |!|0/greater than '0'|Joe   |Andersen|jj@foo.com                                                       |
    |!|2                 |Henry |Hansen  |henry123@foo2.com/matches '[\w]+@([a-z]+)(\.[a-z]+)+' ignore case|
    |=|4                 |Monica|Larsen  |monsmi22@bar.com                                                 |
    +-+------------------+------+--------+-----------------------------------------------------------------+
  SCENARIO RESULT: Failed after 8ms
    Step 3: System.InvalidOperationException : Parameter 'users' verification failed: [0].Id: expected: greater than '0', but got: '0'
    		[1].Email: expected: matches '[\w]+@([a-z]+)(\.[a-z]+)+' ignore case, but got: 'henry123@foo2.com'
    	at LightBDD.Core.Execution.Implementation.RunnableStep.VerifyParameterResults() in D:\dev\LightBDD\src\LightBDD.Core\Execution\Implementation\RunnableStep.cs:line 174
    	at LightBDD.Core.Execution.Implementation.RunnableStep.RunStepAsync() in D:\dev\LightBDD\src\LightBDD.Core\Execution\Implementation\RunnableStep.cs:line 146
```
[[images/advanced-steps-parameters-tablevalidator_v370.png]]

### Building tables
#### Inferring table columns

All of the tabular parameter types are generics of `TRow`, where `TRow` itself may be a class, struct, flat collection or dictionary.
  
When tables are being created with methods like `Table.For()` / `Table.ExpectData()` / `enumerable.ToTable()` / `enumerable.ToVerifiableDataTable()`, and no further customization is used, the columns of the table are automatically inferred by LightBDD, where following rules are used:
* if the row is a simple type (primitive, string, object), one column `Item` is inferred and value will be the row object itself,
* if row type implements `IDictionary<string,object>` (which includes `ExpandoObject` type), the dictionary keys will be used as columns and dictionary values as column values,
* if row type itself is a collection implementing `IList`, the longest collection will be used to generate columns with names like `[N]`; Also the `Length` column will be added to reflect the collection size in that row (if used for `VerifiableDataTable<TRow>`),
* finally, if none of the above is true, the rows type will be scanned for fields and properties which will be used as columns.

In addition to those rules, if `TRow` is `object`, LightBDD will check if all rows are of the same type and use that type in column detection.

Example:

_Please note that example uses only `InputTable<TRow>` but the same detection mechanism works for `VerifiableDataTable<TRow>`._

```c#
[Scenario]
public void Retrieving_user_details()
{
    var userDictionary = new Dictionary<string, User>
    {
        {"keyA",new User(0, "Joe", "Andersen", "jj@foo.com")},
        {"keyB",new User(2, "Henry", "Hansen", "henry123@foo2.com")}
    };

    var json = @"[
{""Name"":""Joe"",""Surname"":""Smith"",""ContactType"":""email"",""Email"":""joe.smith@mymail.com""},
{""Name"":""Adam"",""Surname"":""Kowalski"",""ContactType"":""phone"",""Phone"":""00441122233444""},
{""Name"":""Mary"",""Surname"":""Adams"",""ContactType"":""postal"",""Mail"":""XX1 1XX, Hight Street 55""}
]";
    IEnumerable<dynamic> jsonAsExpando = JsonConvert.DeserializeObject<ExpandoObject[]>(json);
    Runner.RunScenario(

        _ => Given_poco(Table.For(
            new User(0, "Joe", "Andersen", "jj@foo.com"),
            new User(2, "Henry", "Hansen", "henry123@foo2.com"),
            new User(3, "Marry", "Davis", "ma31@bar.com"))),

        _ => Given_primitives(Enumerable.Range(0, 10).ToTable()),

        // various type objects
        _ => Given_some_objects(Table.For<object>(0, "abc", 3.14, null)),

        // object array but of the same types
        _ => Given_some_objects(Table.For<object>(
            new User(0, "Joe", "Andersen", "jj@foo.com"),
            new User(2, "Henry", "Hansen", "henry123@foo2.com"))),

        _ => Given_arrays(Table.For(new[] { 0, 1, 2 }, new[] { 3, 4, 5, 6 }, new[] { 7, 8 })),

        _ => Given_dictionary(userDictionary.ToTable()),

        _ => Given_dynamic_expando(jsonAsExpando.ToTable()));
}

private void Given_dynamic_expando(InputTable<dynamic> expando) { /* ... */ }
private void Given_dictionary(InputTable<KeyValuePair<string, User>> dictionary) { /* ... */ }
private void Given_some_objects(InputTable<object> objects) { /* ... */ }
private void Given_arrays(InputTable<int[]> arrays) { /* ... */ }
private void Given_primitives(InputTable<int> primitives) { /* ... */ }
private void Given_poco(InputTable<User> poco) { /* ... */ }
}
```
```
SCENARIO: Retrieving user details
  STEP 1/7: GIVEN poco "<table>"...
  STEP 1/7: GIVEN poco "<table>" (Passed after 14ms)
    poco:
    +-----------------+--+-----+--------+
    |Email            |Id|Name |Surname |
    +-----------------+--+-----+--------+
    |jj@foo.com       |0 |Joe  |Andersen|
    |henry123@foo2.com|2 |Henry|Hansen  |
    |ma31@bar.com     |3 |Marry|Davis   |
    +-----------------+--+-----+--------+
  STEP 2/7: AND primitives "<table>"...
  STEP 2/7: AND primitives "<table>" (Passed after <1ms)
    primitives:
    +----+
    |Item|
    +----+
    |0   |
    |1   |
    |2   |
    |3   |
    |4   |
    |5   |
    |6   |
    |7   |
    |8   |
    |9   |
    +----+
  STEP 3/7: AND some objects "<table>"...
  STEP 3/7: AND some objects "<table>" (Passed after <1ms)
    objects:
    +------+
    |Item  |
    +------+
    |0     |
    |abc   |
    |3.14  |
    |<null>|
    +------+
  STEP 4/7: AND some objects "<table>"...
  STEP 4/7: AND some objects "<table>" (Passed after <1ms)
    objects:
    +-----------------+--+-----+--------+
    |Email            |Id|Name |Surname |
    +-----------------+--+-----+--------+
    |jj@foo.com       |0 |Joe  |Andersen|
    |henry123@foo2.com|2 |Henry|Hansen  |
    +-----------------+--+-----+--------+
  STEP 5/7: AND arrays "<table>"...
  STEP 5/7: AND arrays "<table>" (Passed after <1ms)
    arrays:
    +---+---+------+------+
    |[0]|[1]|[2]   |[3]   |
    +---+---+------+------+
    |0  |1  |2     |<none>|
    |3  |4  |5     |6     |
    |7  |8  |<none>|<none>|
    +---+---+------+------+
  STEP 6/7: AND dictionary "<table>"...
  STEP 6/7: AND dictionary "<table>" (Passed after <1ms)
    fromDictionary:
    +----+-----------------+--+-----+--------+
    |Key |Email            |Id|Name |Surname |
    +----+-----------------+--+-----+--------+
    |keyA|jj@foo.com       |0 |Joe  |Andersen|
    |keyB|henry123@foo2.com|2 |Henry|Hansen  |
    +----+-----------------+--+-----+--------+
  STEP 7/7: AND dynamic expando "<table>"...
  STEP 7/7: AND dynamic expando "<table>" (Passed after <1ms)
    expando:
    +-----------+--------------------+------------------------+----+--------------+--------+
    |ContactType|Email               |Mail                    |Name|Phone         |Surname |
    +-----------+--------------------+------------------------+----+--------------+--------+
    |email      |joe.smith@mymail.com|<none>                  |Joe |<none>        |Smith   |
    |phone      |<none>              |<none>                  |Adam|00441122233444|Kowalski|
    |postal     |<none>              |XX1 1XX, Hight Street 55|Mary|<none>        |Adams   |
    +-----------+--------------------+------------------------+----+--------------+--------+
  SCENARIO RESULT: Passed after 180ms
```

#### Customizing table columns

If default column detection does not fulfill the needs, it is possible to customize them with using the creation methods accepting `Action<IInputTableBuilder<T>> definitionBuilder`, `Action<IVerifiableDataTableBuilder<TRow>> definitionBuilder` or `Action<ITableValidatorBuilder<TRow>> definitionBuilder` depending on the type of table is being built.

The builders offer 3 kinds of methods to use:
* `WithInferredColumns()` (available in `InputTable<>` and `VerifiableDataTable<>`) that will try to infer the columns automatically (since version 3.6.0 it is possible to choose column sorting method to either follow declaration or name order),
* `WithColumn()` (available in all builders) that will allow to name column, specify expression extracting its value (where purely calculated columns are also possible) and specify the expectation expression,
* `WithKey()` (available only for `VerifiableDataTable<>`) that has the same functionality like `WithColumn()` but also marks the column as a key.

Please note here that it is possible to mix `WithInferredColumns()` with `WithColumn()` and `WithKey()`, where columns created explicitly will take precedence over inferred ones (i.e. they will override them).

## Tree-hierarchy parameters

Since version 3.6.0, LightBDD offers the ability to provide detailed insights into the object structure and structural verification of actual versus expected object trees.

Below, there is an example of a tree parameter:
[[images/advanced-steps-parameters-tree_v370.png]]

Unlike tabular parameters, the tree parameter supports representing the multi-level tree structure of the object model, where each node is represented by the name-value pair, like: `Name: Joe Jonnes`

The node background color represents if a node has been successfully verified (green), failed verification (red), or did not participate in the verification (pink).

If the node represents an object or an array, all its child nodes that have singular value (i.e. value nodes) are placed horizontally, on the same level as the parent. `Email`, `Name`, and `PhoneNumber` are all value nodes and are placed in the same row as their parent `Contact`.

All child nodes that themselves have sub-nodes are arranged vertically, under the parent node - i.e. both `Contact` and `Address` nodes are placed under their parent `[0]`.

Nodes are arranged by their names or by array item index. Any unexpected or surplus nodes are placed behind or under the expected nodes - that is why an `$[0].Address` node is placed under `$[0].Contact`.

Verifiable tree rows start with an indicator, highlighting if the given row has any failed nodes (`!`), successful nodes (`=`) or nodes with non-applicable status (` `).

### InputTree

`InputTree<TData>` provides insights into the object structure upon progress and results rendering.

The following code presents an example usage:

```c#
[Scenario]
public void Persisting_address_book()
{
    Runner.RunScenario(
        _ => Given_an_address_book_with_contacts(new[]
        {
            new ContactAddress("Joey",
                new Contact("Joe Jonnes", "666777888", "joe67@email.com"),
                new PostalAddress("UK", "London", "AB1 2CD", "47 Main Street")),
            new ContactAddress("Janek",
                new Contact("Jan Nowak", "123654789", "nowak33@email.com"),
                new PostalAddress("Poland", "Kraków", "31-042", "Rynek Główny 1"))
        }),
        /* ... */);
}
/*...*/

private void Given_an_address_book_with_contacts(InputTree<ContactAddress[]> contacts)
{
    var input = contacts.Input;
    /* ... */
}
```
which renders the following output:
[[images/advanced-steps-parameters-inputtree.png]]

```
  STEP 1/4: GIVEN an address book with contacts "<tree>" (Passed after 2ms)
    contacts:
      $: <array:2>
      $[0]: <object>
      $[0].Address: <object>
      $[0].Address.Address: 47 Main Street
      $[0].Address.City: London
      $[0].Address.Country: UK
      $[0].Address.PostCode: AB1 2CD
      $[0].Alias: Joey
      $[0].Contact: <object>
      $[0].Contact.Email: joe67@email.com
      $[0].Contact.Name: Joe Jonnes
      $[0].Contact.PhoneNumber: 666777888
      $[1]: <object>
      $[1].Address: <object>
      $[1].Address.Address: Rynek Główny 1
      $[1].Address.City: Kraków
      $[1].Address.Country: Poland
      $[1].Address.PostCode: 31-042
      $[1].Alias: Janek
      $[1].Contact: <object>
      $[1].Contact.Email: nowak33@email.com
      $[1].Contact.Name: Jan Nowak
      $[1].Contact.PhoneNumber: 123654789
```
<details>
<summary>The used model itself is composed of the plain classes - expand to see details</summary>

```c#
public class ContactAddress
{
    public string Alias { get; }
    public Contact Contact { get; }
    public PostalAddress Address { get; }

    public ContactAddress(string alias, Contact contact, PostalAddress address)
    {
        Alias = alias;
        Contact = contact;
        Address = address;
    }
}
public class Contact
{
    public string Name { get; }
    public string PhoneNumber { get; }
    public string Email { get; }

    public Contact(string name, string phoneNumber, string email)
    {
        PhoneNumber = phoneNumber;
        Email = email;
        Name = name;
    }
}
public class PostalAddress
{
    public string Address { get; }
    public string City { get; }
    public string PostCode { get; }
    public string Country { get; }

    public PostalAddress(string country, string city, string postCode, string address)
    {
        Address = address;
        City = city;
        PostCode = postCode;
        Country = country;
    }
}
```
</details>

The `Given_an_address_book_with_contacts()` step method accepts `InputTree<ContactAddress[]> contacts` parameter, where the input data of this parameter is accessible via `Input` property.

The scenario method can pass the input data to the step method in one of the following ways:
* by using implicit conversion (presented in this example),
* by calling `Tree.For()` method, i.e. `Tree.For(new []{ new ContactAddress(/*...*/), /*...*/})`.


#### Input Tree Options

`Tree.For()` method allows providing an additional `InputTreeOptions` parameter, with the following options:
* `ExcludeNullProperties` - Determines if properties of `null` values should be excluded or captured on the input tree. By default, it is set to `true`

The following example presents the difference:
```c#
[Scenario]
public void Managing_contacts()
{
    var contacts = new[]
    {
        new ContactAddress
        {
            Alias = "Joey",
            Contact = new() { Name = "Joe Jonnes", Email = "joe67@email.com" },
            Address = new() { City = "London", PostCode = "AB1 2CD", Address = "47 Main Street" }
        },
        new ContactAddress
        {
            Alias = "Janek",
            Contact = new() { Name = "Jan Nowak", PhoneNumber = "123654789", Email = "nowak33@email.com" }
        }
    };

    Runner.RunScenario(
        _ => Given_contacts(Tree.For(contacts)),
        _ => Given_contacts(Tree.For(contacts, InputTreeOptions.Default.WithExcludeNullProperties(true))),
        /* ... */
        );
}
```
_Note: the model has been adjusted slightly to allow explicit property initialization_

[[images/advanced-steps-parameters-inputtree_options.png]]

While both steps get the same input, the second step renders the tree without any `null` values, resulting in a more compact view that focuses more on provided data.

### VerifiableTree

`VerifiableTree` and `VerifiableTree<TData>` types allow detailed structural verification of actual versus expected object trees.

The following code presents an example usage:
```c#
[Scenario]
public void Adding_contacts()
{
    Runner.RunScenario(
        _ => Given_an_empty_address_book(),
        _ => When_I_associate_contact_with_address_as_alias(
            new Contact("Joe Jonnes", "666777888", "joe67@email.com"),
            new PostalAddress("UK", "London", "AB1 2CD", "47 Main Street"),
            "Joey"),
        _ => When_I_associate_contact_with_address_as_alias(
            new Contact("Jan Nowak", "123654789", "nowak33@email.com"),
            new PostalAddress("Poland", "Kraków", "31-042", "Rynek Główny 1"),
            "Janek"),
        _ => Then_address_book_should_contain_contacts(Tree.ExpectEquivalent(new[]
        {
            new Contact("Jan Nowak", "123654789", "nowak33@email.com"),
            new Contact("Joel Jonnes", "666777888", "joe67@email.com")
        })));
}
/*...*/
private void Then_address_book_should_contain_contacts(VerifiableTree<Contact[]> contacts)
{
    contacts.SetActual(_book.GetContacts());
}
```
[[images/advanced-steps-parameters-verifiabletree_equivalent.png]]
```
  ...
  STEP 4/4: THEN address book should contain contacts "<tree>" (Failed after 20ms)
    contacts:
    = $: <array:2>
    = $[0]: <object>
    = $[0].Email: nowak33@email.com
    = $[0].Name: Jan Nowak
    = $[0].PhoneNumber: 123654789
    = $[1]: <object>
    = $[1].Email: joe67@email.com
    ! $[1].Name: Joel Jonnes/Joe Jonnes
    = $[1].PhoneNumber: 666777888
  SCENARIO RESULT: Failed after 61ms
    Step 4: System.InvalidOperationException : Parameter 'contacts' verification failed: $[1].Name: expected: equals 'Joel Jonnes', but got: 'Joe Jonnes'
```

The `Then_address_book_should_contain_contacts()` step method accepts `VerifiableTree<Contact[]> contacts` parameter, where the provided expected data can be retrieved via `contacts.Expected` property, and the actual value is set via `contacts.SetActual()` method.  
_Note: Similarly to other parameter types, providing an actual value that does not match the expectations will not cause the method to throw an exception immediately, but rather will be verified by LightBDD engine after the step method is finished. This allows to have multiple parameters and verifying them independently within single step method_.

The scenario method can specify verifiable tree parameter by calling one of the available `Tree` methods:
* `Tree.ExpectStrictMatch()` - expects both models and their member instances to be of the same type and equal values of corresponding properties or collection items as well as the same length of corresponding collections;
* `Tree.ExpectEquivalent()` - expects both models to have the equivalent structure and equal values of corresponding properties or collection items as well as the same length of corresponding collections. Unlike `ExpectStrictMatch()`, both models and their members can be represented by different types, which enables comparison of different collection types or structurally equivalent types (domain models, ExpandoObjects, JsonElements, and anonymous types). This mode allows using [[Expectation Expressions]] on the expected model, which if specified, would be used to verify actual model values;
* `Tree.ExpectAtLeastContaining()` - similar to `Tree.ExpectEquivalent()` but allows the actual model to have additional properties or collection items that will be present on the reports but not participate in the verification (their verification status will be `NotApplicable`);
* `Tree.ExpectContaining()` - similar to `Tree.ExpectAtLeastContaining()` but any additional properties or collection items of the actual model will be excluded from the reports and verification;
* `Tree.Expect()` - general method allowing to build `VerifiableTree<T>` and configure its behavior by providing `VerifiableTreeOptions` parameter.

#### Tree.ExpectStrictMatch
This is the most restrictive verification mode, where both object trees have to have exactly the same structure and their nodes have to have the same type and equal values.

Assuming the following code:

```c#
/*...*/
_ => Then_address_book_should_contain_contacts(Tree.ExpectStrictMatch(new[]
{
    new Contact("Jan Nowak", "123654789", "nowak33@email.com"),
    new Contact("Joel Jonnes", "666777888", "joe67@email.com")
}))
/*...*/
private void Then_address_book_should_contain_contacts(VerifiableTree<Contact[]> contacts)
{
    contacts.SetActual(_book.GetContacts());
}
/*...*/
public class AddressBook
{
    private readonly Dictionary<string, ContactAddress> _contactsByEmail = new Dictionary<string, ContactAddress>();
    /*...*/
    public IEnumerable<Contact> GetContacts() => _contactsByEmail.Values.Select(x => x.Contact).OrderBy(x => x.Name);
}
```
... the step will fail on both, collection types mismatch and not matching name:
```
  STEP 4/4: THEN address book should contain contacts "<tree>" (Failed after 20ms)
    contacts:
    ! $: <array:2>/<array:2>
    = $[0]: <object>
    = $[0].Email: nowak33@email.com
    = $[0].Name: Jan Nowak
    = $[0].PhoneNumber: 123654789
    = $[1]: <object>
    = $[1].Email: joe67@email.com
    ! $[1].Name: Joel Jonnes/Joe Jonnes
    = $[1].PhoneNumber: 666777888
  SCENARIO RESULT: Failed after 59ms
    Step 4: System.InvalidOperationException : Parameter 'contacts' verification failed: $: expected 'Example.Domain.Domain.Contact[]' type, but got 'System.Linq.OrderedEnumerable`2[Example.Domain.Domain.Contact,System.String]'
    		$[1].Name: expected: equals 'Joel Jonnes', but got: 'Joe Jonnes'
```

#### Tree.ExpectEquivalent
This mode expects both models to have the equivalent structure and equal values of corresponding properties or collection items as well as the same length of corresponding collections.

Unlike `ExpectStrictMatch()`, both models and their members can be represented by different types, which enables comparison of different collection types or structurally equivalent types (domain models, ExpandoObjects, JsonElements, and anonymous types).

The following example presents usage of anonymous types for expressing expectations:
```c#
_ => Then_address_book_should_contain_postal_addresses(Tree.ExpectEquivalent(new[]
{
    new { Country = "Poland", City = "Kraków", PostCode = "31-042", Address = "Rynek Główny 1" },
    new { Country = "UK", City = "London", PostCode = "AB1 2CD", Address = "47 Main Street" }
}))

/*...*/
private void Then_address_book_should_contain_postal_addresses(VerifiableTree addresses)
{
    addresses.SetActual(_book.GetAddresses());
}
/*...*/
public class AddressBook
{
    private readonly Dictionary<string, ContactAddress> _contactsByEmail = new Dictionary<string, ContactAddress>();
    /*...*/
    public IEnumerable<PostalAddress> GetAddresses() => _contactsByEmail.Values.Select(x => x.Address)
        .OrderBy(x => x.Country).ThenBy(x => x.PostCode);
}
```
[[images/advanced-steps-parameters-verifiabletree_equivalent_anonymous.png]]
The `VerifiableTree` is created with a model made of anonymous type. The step method accepts `VerifiableTree addresses`, where the `addresses.Expected` property is of `object` type. The actual model however is represented by `IEnumerable<PostalAddress>` with an underlying type of Linq query product.

By default, LightBDD supports also a comparison of trees made from domain models, ExpandoObjects and System.Text.Json.JsonElements, which may become handy for testing API responses or persisted state.
The following example presents verification of the domain model against JSON loaded with System.Text.Json and Newtonsoft:

```c#
[Scenario]
public void Persisting_address_book()
{
    Runner.RunScenario(
        _ => Given_an_address_book_with_contacts(new[]
        {
            new ContactAddress("Joey",
                new Contact("Joe Jonnes", "666777888", "joe67@email.com"),
                new PostalAddress("UK", "London", "AB1 2CD", "47 Main Street")),
            new ContactAddress("Janek",
                new Contact("Jan Nowak", "123654789", "nowak33@email.com"),
                new PostalAddress("Poland", "Kraków", "31-042", "Rynek Główny 1"))
        }),
        _ => When_I_persist_book_as_json(),
        _ => Then_address_book_should_match_persisted_json(Tree.ExpectEquivalent(JsonDocument.Parse(_json, default).RootElement)),
        _ => Then_address_book_should_match_persisted_json(Tree.ExpectEquivalent(JsonConvert.DeserializeObject<ExpandoObject>(_json))));
}

private void When_I_persist_book_as_json()
{
    _json = JsonSerializer.Serialize(_book);
}

private void Then_address_book_should_match_persisted_json(VerifiableTree json)
{
    StepExecution.Current.Comment($"Underlying type: {json.Expected?.GetType().Name}");
    json.SetActual(_book);
}
```
[[images/advanced-steps-parameters-verifiabletree_equivalent_json.png]]

This mode allows also using [[Expectation Expressions]] on the expected model, which if specified, would be used to verify actual model values:

```c#
class DataRecord
{
    public Guid Id { get; set; }
    public DateTimeOffset ModifiedDate { get; set; }
    public string Name { get; set; }
}

[Scenario]
public void Saving_data()
{
    var testRunDate = DateTimeOffset.UtcNow;

    Runner.RunScenario(
        _ => Given_no_saved_records(),
        _ => When_I_save_records(new[] { "Record 1", "Record 2" }),
        _ => Then_the_saved_records_should_match_expectation(Tree.ExpectEquivalent(new[]
        {
            new
            {
                Id = Expect.To.Not.Equal(Guid.Empty),
                ModifiedDate = Expect.To.BeGreaterOrEqual(testRunDate),
                Name = Expect.To.BeLike("Recr*")
            },
            new
            {
                Id = Expect.To.Equal(Guid.Empty),
                ModifiedDate = Expect.To.BeLessThan(testRunDate),
                Name = Expect.To.Equal("Record 2")
            },
        }))
    );
}

private List<DataRecord> _records = new List<DataRecord>();

private void Given_no_saved_records()
{
    _records.Clear();
}

private void When_I_save_records(InputTree<string[]> records)
{
    foreach (var name in records.Input)
    {
        _records.Add(new DataRecord { Id = Guid.NewGuid(), ModifiedDate = DateTimeOffset.UtcNow, Name = name });
        Thread.Sleep(TimeSpan.FromSeconds(1));
    }
}

private void Then_the_saved_records_should_match_expectation(VerifiableTree expectation)
{
    expectation.SetActual(_records);
}
```
[[images/advanced-steps-parameters-verifiabletree_equivalent_expectations.png]]

#### Tree.ExpectAtLeastContaining
This mode allows verifying that the actual tree contains all nodes specified on the expected tree and that all the node values match.
Any additional nodes that are present on the actual tree will be present on the reports but not participate in the verification (their verification status will be `NotApplicable`):

```c#
[Scenario]
public void Matching_addresses_by_email()
{
    Runner.RunScenario(
        _ => Given_an_empty_address_book(),
        _ => When_I_associate_contact_with_address_as_alias(
            new Contact("Joe Jonnes", "666777888", "joe67@email.com"),
            new PostalAddress("UK", "London", "AB1 2CD", "47 Main Street"),
            "Joey"),
        _ => When_I_associate_contact_with_address_as_alias(
            new Contact("Jan Nowak", "123654789", "nowak33@email.com"),
            new PostalAddress("Poland", "Kraków", "31-042", "Rynek Główny 1"),
            "Janek"),
        _ => Then_address_by_email_should_match(Tree.ExpectAtLeastContaining(new Dictionary<string, object>
        {
            {
                "nowak33@email.com",
                new
                {
                    Address = new { City = "Kraków", PostCode = "31-042", Address = "Rynek Główny 1" }
                }
            },
            {
                "joe67@email.com",
                new
                {
                    Address = new { City = "London", PostCode = "AB1 2CD", Address = "47 Main Street" }
                }
            }
        })));
}

private void Then_address_by_email_should_match(VerifiableTree match)
{
    match.SetActual(_book.ContactsByEmail);
}
```
[[images/advanced-steps-parameters-verifiabletree_atleastcontaining.png]]  
_Note: Please note that all surplus nodes are represented with a different background color._

#### Tree.ExpectContaining
This mode allows verifying that the actual tree contains all nodes specified on the expected tree and that all the node values match.
Any additional nodes that are present on the actual tree will be excluded from verification and the report:

```c#
[Scenario]
public void Matching_addresses_by_email()
{
    Runner.RunScenario(
        _ => Given_an_empty_address_book(),
        _ => When_I_associate_contact_with_address_as_alias(
            new Contact("Joe Jonnes", "666777888", "joe67@email.com"),
            new PostalAddress("UK", "London", "AB1 2CD", "47 Main Street"),
            "Joey"),
        _ => When_I_associate_contact_with_address_as_alias(
            new Contact("Jan Nowak", "123654789", "nowak33@email.com"),
            new PostalAddress("Poland", "Kraków", "31-042", "Rynek Główny 1"),
            "Janek"),
        _ => Then_address_by_email_should_match(Tree.ExpectContaining(new Dictionary<string, object>
        {
            {
                "nowak33@email.com",
                new
                {
                    Address = new { City = "Kraków", PostCode = "31-042", Address = "Rynek Główny 1" }
                }
            },
            {
                "joe67@email.com",
                new
                {
                    Address = new { City = "London", PostCode = "AB1 2CD", Address = "47 Main Street" }
                }
            }
        })));
}
```
[[images/advanced-steps-parameters-verifiabletree_containing.png]]

### Object Tree Mapping

The InputTree and VerifiableTree structure is created by analysis and mapping of provided expected and actual object instances. The mapping behavior can be configured during [LightBDD Configuration](LightBDD-Configuration):
```c#
protected override void OnConfigure(LightBddConfiguration configuration)
{
    configuration.ObjectTreeConfiguration().ConfigureBuilder(
        ObjectTreeBuilderOptions.Default.AppendMapper(/*...*/));
}
```
... where the [ObjectTreeBuilderOptions](https://github.com/LightBDD/LightBDD/blob/master/src/LightBDD.Framework/Parameters/ObjectTrees/ObjectTreeBuilderOptions.cs) class provides a set of methods to configure tree mapping.

The formatting of node values is controlled by standard [Parameter Value Formatting](Formatting-Parameterized-Steps#formatting-parameter-values) rules.

_Continue reading: [Expectation Expressions](Expectation-Expressions)_