By default, after all tests are finished, **FeaturesSummary.xml** would be created in project bin folder with xml summary like:

```xml
<?xml version="1.0" encoding="utf-8"?>
<TestResults>  
  <Feature Name="Login feature" Label="Story-1">
    <Description>In order to access personal data
As an user
I want to login into system</Description>
    <Scenario Status="Failed" Name="Anonymous login name should allow to log in" Label="Ticket-1">
      <Step Status="Passed" Number="1" Name="Given user is about to login" />
      <Step Status="Passed" Number="2" Name="Given user entered anonymous login" />
      <Step Status="Passed" Number="3" Name="When user clicked login button" />
      <Step Status="Failed" Number="4" Name="Then login is successful" />
      <Step Status="NotRun" Number="5" Name="Then welcome message is returned containing user name" />
      <StatusDetails>Login should succeeded
  Expected: True
  But was:  False
      </StatusDetails>
    </Scenario>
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

It is possible to alter default behavior and customize format and location of summary file as well as generate multiple summary files, by adding custom configuration to app.config.

Below, an example app.config file is presented (for full example, please check [LightBDD.Example](https://github.com/Suremaker/LightBDD/tree/master/LightBDD.Example) project):
```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="lightbdd" type="LightBDD.Configuration.LightBDDConfiguration, LightBDD"/>
  </configSections>
  <lightbdd>
    <summaryWriters>
      <!-- FeatureSummary.xml is added by default. Use <clear /> to remove it.-->
      <add formatter="LightBDD.Results.Formatters.PlainTextResultFormatter, LightBDD" output="Reports/FeatureSummary.txt"/>
      <add formatter="LightBDD.Results.Formatters.HtmlResultFormatter, LightBDD" output="Reports/FeatureSummary.html"/>
    </summaryWriters>
  </lightbdd>
</configuration>
```
With this configuration, three summary files would be created:
* FeatureSumary.xml file in XML format (it is added by default but can be removed)
* FeatureSummary.txt file in plain format, that would be created in *Reports* sub directory,
* FeatureSummary.html file in HTML format, that would be created in *Reports* sub directory.
It is also worth to mention that *Reports* folder would be automatically created if does not exist yet.

Currently, **LightBDD** framework offers following types of **IResultFormatter** implementations, that can be used for summary formatting:
* LightBDD.Results.Formatters.**XmlResultFormatter**,
* LightBDD.Results.Formatters.**PlainTextResultFormatter**,
* LightBDD.Results.Formatters.**HtmlResultFormatter**.

Finally it is possible to implement custom feature aggregator, that would collect all feature results, and perform some defined action at the end of test run. The custom aggregator implementation can be assigned to **FeatureCoordinator.Instance.Aggregator** property and the best time to do it is before any tests run.

_Continue reading: 5. [Feature Fixture](Feature-Fixture)_