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

Before each step execution, a step number and name is printed, which allows developers to track long running scenarios.
After step execution is finished, a step status and execution time is printed.

A custom implementation of progress notification can be injected to **BDDRunner** class by its constructor.
If tests are using **FeatureFixture** class, it is possible to customize progress notification by overriding **CreateProgressNotifier()** method.

_Continue reading: 4. [Generating Summary File](Generating-Summary-File)_