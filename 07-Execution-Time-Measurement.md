During scenario execution, **LightBDD** framework captures execution start time and duration of each scenario and step.

Execution times are displayed on console during scenario execution:
```
SCENARIO: [Ticket-2] Receiving invoice for products
  STEP 1/7: GIVEN Product "wooden desk" is available in products storage
  STEP 1/7: Passed after 128ms
  STEP 2/7: AND Product "wooden shelf" is available in products storage
  STEP 2/7: Passed after 967ms
  STEP 3/7: WHEN Customer buys product "wooden desk"
  STEP 3/7: Passed after 443ms
  STEP 4/7: AND Customer buys product "wooden shelf"
  STEP 4/7: Passed after 671ms
  STEP 5/7: THEN Invoice is sent to customer
  STEP 5/7: Passed after 258ms
  STEP 6/7: AND Invoice contains product "wooden desk" with price of "62" pounds
  STEP 6/7: Passed after <1ms
  STEP 7/7: AND Invoice contains product "wooden shelf" with price of "37" pounds
  STEP 7/7: Passed after <1ms
  SCENARIO RESULT: Passed after 2s 484ms
```

Execution start and execution time (duration) are also available in feature summary reports:
```xml
<?xml version="1.0" encoding="utf-8"?>
<TestResults>
  <Summary TestExecutionStart="2014-10-20T22:24:30.2338877Z" TestExecutionTime="PT0.0351889S">
    <Features Count="1" />
    <Scenarios Count="1" Passed="1" Failed="0" Ignored="0" />
    <Steps Count="7" Passed="7" Failed="0" Ignored="0" NotRun="0" />
  </Summary>
  <Feature Name="Invoice feature" Label="Story-2">
    <Description>In order to pay for products
As a customer
I want to receive invoice for bought items</Description>
    <Scenario Status="Passed" Name="Receiving invoice for products" Label="Ticket-4" ExecutionStart="2014-10-20T22:24:30.2338877Z" ExecutionTime="PT0.0351889S">
      <Step Status="Passed" Number="1" Name="GIVEN Product &quot;wooden desk&quot; is available in products storage" ExecutionStart="2014-10-20T22:24:30.238891Z" ExecutionTime="PT0.0001903S" />
      <Step Status="Passed" Number="2" Name="AND Product &quot;wooden shelf&quot; is available in products storage" ExecutionStart="2014-10-20T22:24:30.2529018Z" ExecutionTime="PT0.0000032S" />
      <Step Status="Passed" Number="3" Name="WHEN Customer buys product &quot;wooden desk&quot;" ExecutionStart="2014-10-20T22:24:30.2538759Z" ExecutionTime="PT0.0001856S" />
      <Step Status="Passed" Number="4" Name="AND Customer buys product &quot;wooden shelf&quot;" ExecutionStart="2014-10-20T22:24:30.2546405Z" ExecutionTime="PT0.0000046S" />
      <Step Status="Passed" Number="5" Name="THEN Invoice is sent to customer" ExecutionStart="2014-10-20T22:24:30.2666508Z" ExecutionTime="PT0.0002551S" />
      <Step Status="Passed" Number="6" Name="AND Invoice contains product &quot;wooden desk&quot; with price of &quot;62&quot; pounds" ExecutionStart="2014-10-20T22:24:30.2676506Z" ExecutionTime="PT0.0001768S" />
      <Step Status="Passed" Number="7" Name="AND Invoice contains product &quot;wooden shelf&quot; with price of &quot;37&quot; pounds" ExecutionStart="2014-10-20T22:24:30.2686512Z" ExecutionTime="PT0.0000055S" />
    </Scenario>
  </Feature>
</TestResults>
```
The XML report is most precise, while times in HTML/Plain Text reports are shortened to most significant order of magnitude to make it easier to read.

Please note that sum of step execution times is usually smaller than scenario execution time. It is because step execution time covers only step method execution, while scenario execution time includes framework overhead to run each step (preparation, parameterized steps argument evaluation, step result collection, etc.).

_Continue reading: [8. FeatureFixture](08-Feature-Fixture)_