During run, the test progress would be printed on console, like:

```
FEATURE: [Story-1] Login feature
  In order to access personal data
  As an user
  I want to login into system

SCENARIO: [Ticket-1] Successful login
  STEP 1/6: GIVEN the user is about to login...
  STEP 1/6: GIVEN the user is about to login (Passed after 9ms)
  STEP 2/6: AND the user entered valid login...
  STEP 2/6: AND the user entered valid login (Passed after <1ms)
  STEP 3/6: AND the user entered valid password...
  STEP 3/6: AND the user entered valid password (Passed after <1ms)
  STEP 4/6: WHEN the user clicks login button...
  STEP 4/6: WHEN the user clicks login button (Passed after 182ms)
  STEP 5/6: THEN the login operation should be successful...
  STEP 5/6: THEN the login operation should be successful (Passed after 5ms)
  STEP 6/6: AND a welcome message containing user name should be returned...
  STEP 6/6: AND a welcome message containing user name should be returned (Passed after 14ms)
  SCENARIO RESULT: Passed after 233ms
```

Before each step execution, a step number and name is printed, which allows developers to track long running scenarios.
After step execution is finished, a step status and execution time is printed.

The presented representation of progress text is provided by **ConsoleProgressNotifier** class which is default for most of the LightBDD integrations.
Since version 1.7.0 a following notifier classes are also present:

Notifier class|Description|Default usage|Output
--------------|-----------|-------------|------
SimplifiedConsoleProgressNotifier | dedicated for parallel executions, displays only information about scenarios| xUnit | ```Finished=0, Failed=0, Pending=1: starting: No product in stock``` ```Finished=1, Failed=0, Pending=0: PASSED: No product in stock```
DelegatingProgressNotifier | delegates notifications to a list of notifiers | xUnit | N/A
XUnitOutputProgressNotifier | xUnit only. Allows to display progress in Visual Studio test window.| xUnit | same as ConsoleProgressNotifier

A custom implementation of progress notification can be injected to **BDDRunner** class by its constructor.
If tests are using **FeatureFixture** class, it is possible to customize progress notification by overriding **CreateProgressNotifier()** method.

_Continue reading: [6. Generating Summary File](06-Generating-Summary-File)_