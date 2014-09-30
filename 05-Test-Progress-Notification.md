During run, the test progress would be printed on console, like:

```
FEATURE: [Story-1] Login feature
  In order to access personal data
  As an user
  I want to login into system

SCENARIO: [Ticket-1] Successful login
  STEP 1/6: Given user is about to login
  STEP 1/6: Passed after <1ms
  STEP 2/6: Given user entered valid login
  STEP 2/6: Passed after <1ms
  STEP 3/6: Given user entered valid password
  STEP 3/6: Passed after <1ms
  STEP 4/6: When user clicked login button
  STEP 4/6: Passed after <1ms
  STEP 5/6: Then login is successful
  STEP 5/6: Passed after <1ms
  STEP 6/6: Then welcome message is returned containing user name
  STEP 6/6: Passed after 8ms
  SCENARIO RESULT: Passed after 13ms
```

Before each step execution, a step number and name is printed, which allows developers to track long running scenarios.
After step execution is finished, a step status and execution time is printed.

A custom implementation of progress notification can be injected to **BDDRunner** class by its constructor.
If tests are using **FeatureFixture** class, it is possible to customize progress notification by overriding **CreateProgressNotifier()** method.

_Continue reading: [6. Generating Summary File](06-Generating-Summary-File)_