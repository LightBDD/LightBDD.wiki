By default, after all tests are finished, **FeaturesSummary.xml** would be created in project bin folder with xml summary like:

```xml
<?xml version="1.0" encoding="utf-8"?>
<TestResults>  
  <Feature Name="Login feature" Label="Story-1">
    <Description>In order to access personal data
As an user
I want to login into system</Description>
    <Scenario Status="Passed" Name="Successful login" Label="Ticket-1" ExecutionStart="2014-09-28T19:41:28.7527844Z" ExecutionTime="PT0.0132717S">
      <Step Status="Passed" Number="1" Name="Given user is about to login" ExecutionStart="2014-09-28T19:41:28.7527844Z" ExecutionTime="PT0.0000083S" />
      <Step Status="Passed" Number="2" Name="Given user entered valid login" ExecutionStart="2014-09-28T19:41:28.7538126Z" ExecutionTime="PT0.0002164S" />
      <Step Status="Passed" Number="3" Name="Given user entered valid password" ExecutionStart="2014-09-28T19:41:28.7548179Z" ExecutionTime="PT0.0003335S" />
      <Step Status="Passed" Number="4" Name="When user clicked login button" ExecutionStart="2014-09-28T19:41:28.7558172Z" ExecutionTime="PT0.0001609S" />
      <Step Status="Passed" Number="5" Name="Then login is successful" ExecutionStart="2014-09-28T19:41:28.7568179Z" ExecutionTime="PT0.0000065S" />
      <Step Status="Passed" Number="6" Name="Then welcome message is returned containing user name" ExecutionStart="2014-09-28T19:41:28.7568179Z" ExecutionTime="PT0.0084508S" />
    </Scenario> 
  </Feature>
</TestResults>
```

It is possible to alter default behavior and customize format and location of summary file as well as generate multiple summary files, by adding custom configuration to **app.config**.

Below, an example app.config file is presented (for full example, please check [LightBDD.Example](https://github.com/Suremaker/LightBDD/tree/master/LightBDD.Example) project):
```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="lightbdd" type="LightBDD.Configuration.LightBDDConfiguration, LightBDD"/>
  </configSections>
  <lightbdd>
    <summaryWriters>
      <!-- FeaturesSummary.xml is added by default. Use <clear /> to remove it.-->
      <add formatter="LightBDD.Results.Formatters.PlainTextResultFormatter, LightBDD" output="Reports/FeaturesSummary.txt"/>
      <add formatter="LightBDD.Results.Formatters.HtmlResultFormatter, LightBDD" output="Reports/FeaturesSummary.html"/>
    </summaryWriters>
  </lightbdd>
</configuration>
```
With this configuration, three summary files would be created:
* FeaturesSumary.xml file in XML format (it is added by default but can be removed)
* FeaturesSummary.txt file in plain format, that would be created in *Reports* sub directory,
* FeaturesSummary.html file in HTML format, that would be created in *Reports* sub directory.
It is also worth to mention that *Reports* folder would be automatically created if does not exist yet.

Currently, **LightBDD** framework offers following types of **IResultFormatter** implementations, that can be used for summary formatting:
* LightBDD.Results.Formatters.**XmlResultFormatter** ([see example file](https://github.com/Suremaker/LightBDD/blob/master/ExampleSummaryFiles/FeaturesSummary.xml)),
* LightBDD.Results.Formatters.**PlainTextResultFormatter** ([see example file](https://raw.githubusercontent.com/Suremaker/LightBDD/master/ExampleSummaryFiles/FeaturesSummary.txt)),
* LightBDD.Results.Formatters.**HtmlResultFormatter** ([see example file](http://htmlpreview.github.com/?https://github.com/Suremaker/LightBDD/blob/master/ExampleSummaryFiles/FeaturesSummary.html)).

Finally it is possible to implement custom feature aggregator, that would collect all feature results, and perform some defined action at the end of test run. The custom aggregator implementation can be assigned to **FeatureCoordinator.Instance.Aggregator** property and the best time to do it is before any tests run.

_Continue reading: [7. Execution Time Measurement](07-Execution-Time-Measurement)_