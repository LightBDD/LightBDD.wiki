Page version: **2.x** / [1.x](07-Execution-Time-Measurement-(v1.x))

During scenario execution, **LightBDD** framework captures execution start time and duration of each scenario and step.

Execution times are displayed on console during scenario execution:
```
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

The execution starts and durations are also available in reports:
```xml
<?xml version="1.0" encoding="utf-8"?>
<TestResults>
  <Summary TestExecutionStart="2017-02-07T19:35:43.6904208Z" TestExecutionEnd="2017-02-07T19:35:44.4498589Z" TestExecutionTime="PT0.7594381S">
    <Features Count="6" />
    <Scenarios Count="12" Passed="8" Bypassed="1" Failed="1" Ignored="2" />
    <Steps Count="59" Passed="52" Bypassed="1" Failed="1" Ignored="2" NotRun="3" />
  </Summary>
  <Feature Name="Basket feature">
    <Label Name="Story-4" />
    <Description>In order to buy products
As a customer
I want to add products to basket</Description>
    <Scenario Status="Passed" Name="No product in stock" ExecutionStart="2017-02-07T19:35:43.6904208Z" ExecutionTime="PT0.2443671S">
      <Label Name="Ticket-6" />
      <Category Name="Sales" />
      <Step Status="Passed" Number="1" Name="GIVEN product is out of stock" ExecutionStart="2017-02-07T19:35:43.7184389Z" ExecutionTime="PT0.0194404S">
        <StepName StepType="GIVEN" Format="product is out of stock" />
      </Step>
      <Step Status="Passed" Number="2" Name="WHEN customer adds it to the basket" ExecutionStart="2017-02-07T19:35:43.7479593Z" ExecutionTime="PT0.1842157S">
        <StepName StepType="WHEN" Format="customer adds it to the basket" />
        <Comment>Transferring 'product' to the basket</Comment>
      </Step>
      <Step Status="Passed" Number="3" Name="THEN the product addition should be unsuccessful" ExecutionStart="2017-02-07T19:35:43.9320807Z" ExecutionTime="PT0.0021263S">
        <StepName StepType="THEN" Format="the product addition should be unsuccessful" />
      </Step>
      <Step Status="Passed" Number="4" Name="AND the basket should not contain the product" ExecutionStart="2017-02-07T19:35:43.934584Z" ExecutionTime="PT0.0003433S">
        <StepName StepType="AND" Format="the basket should not contain the product" />
      </Step>
    </Scenario>
    <!- ... ->
  </Feature>
  <!- ... ->
</TestResults>
```
The XML report is most precise, while times in HTML/Plain Text reports are shortened to most significant order of magnitude to make it easier to read.

Please note that sum of step execution times is usually smaller than scenario execution time. It is because step execution time covers only step method execution, while scenario execution time includes framework overhead to run each step (preparation, parameterized steps argument evaluation, step result collection, etc.).

_Continue reading: [8. FeatureFixture](08-Feature-Fixture)_