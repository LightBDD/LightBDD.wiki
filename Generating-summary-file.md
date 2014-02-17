After all tests are finished, **FeaturesSummary.xml** would be created in project bin folder with xml summary like:

```xml
<?xml version="1.0" encoding="utf-8"?>
<TestResults>  
  <Feature Name="Login feature" Label="Story-1">
    <Description>In order to access personal data
As an user
I want to login into system</Description>
    <Scenario Status="Passed" Name="Successful login" Label="Ticket-1">
      <Step Status="Passed" Number="1" Name="Given user is about to login" />
      <Step Status="Passed" Number="2" Name="Given user entered valid login" />
      <Step Status="Passed" Number="3" Name="Given user entered valid password" />
      <Step Status="Passed" Number="4" Name="When user clicked login button" />
      <Step Status="Passed" Number="5" Name="Then login is successful" />
      <Step Status="Passed" Number="6" Name="Then welcome message is returned containing user name" />
    </Scenario>    
  </Feature>
</TestResults>
```

It is possible to customize format and location of summary file by changing **FeatureCoordinator.Instance.Aggregator** property value. The best time to do it is before any tests run (like in class with [SetUpFixture] attribute).

To change summary format or location, please instantiate **FeatureSummaryAggregator** and assign it.
It allows to choose type of **IResultFormatter** which can be one of:
* XmlResultFormatter,
* PlainTextResultFormatter,
* HtmlResultFormatter,
* or some custom implementation,
and file location.

Finally it is possible to implement custom aggregator, that would collect all feature results, and perform some defined action at the end of test run.

_Continue reading: 5. [Feature Fixture](Feature-Fixture)_