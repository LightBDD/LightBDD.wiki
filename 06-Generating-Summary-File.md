### Default XML summary generation

By default, after all tests are finished, **FeaturesSummary.xml** would be created in project bin folder with xml summary like:

```xml
<?xml version="1.0" encoding="utf-8"?>
<TestResults>
  <Summary TestExecutionStart="2015-06-21T16:41:30.0407422Z" TestExecutionTime="PT0.1548422S">
    <Features Count="6" />
    <Scenarios Count="11" Passed="7" Bypassed="1" Failed="1" Ignored="2" />
    <Steps Count="55" Passed="48" Bypassed="1" Failed="1" Ignored="2" NotRun="3" />
  </Summary>
  <Feature Name="Basket feature" Label="Story-4">
    <Description>In order to buy products
As a customer
I want to add products to basket</Description>
    <Scenario Status="Passed" Name="No product in stock" Label="Ticket-6" ExecutionStart="2015-06-21T16:41:30.0407422Z" ExecutionTime="PT0.0400985S">
      <Category Name="Sales" />
      <Step Status="Passed" Number="1" Name="GIVEN product is out of stock" ExecutionStart="2015-06-21T16:41:30.0477469Z" ExecutionTime="PT0.0001926S">
        <StepName StepType="GIVEN" Format="product is out of stock" />
      </Step>
      <Step Status="Passed" Number="2" Name="WHEN customer adds it to the basket" ExecutionStart="2015-06-21T16:41:30.0657594Z" ExecutionTime="PT0.0029931S">
        <StepName StepType="WHEN" Format="customer adds it to the basket" />
        <Comment>Transferring 'product' to the basket</Comment>
      </Step>
      <Step Status="Passed" Number="3" Name="THEN the product addition should be unsuccessful" ExecutionStart="2015-06-21T16:41:30.0707627Z" ExecutionTime="PT0.0074772S">
        <StepName StepType="THEN" Format="the product addition should be unsuccessful" />
      </Step>
      <Step Status="Passed" Number="4" Name="AND the basket should not contain the product" ExecutionStart="2015-06-21T16:41:30.0787681Z" ExecutionTime="PT0.0014522S">
        <StepName StepType="AND" Format="the basket should not contain the product" />
      </Step>
    </Scenario>
    <!- ... ->
  </Feature>
  <!- ... ->
</TestResults>
```

### Summary generation configuration

It is possible to alter default behavior and customize format and location of summary file as well as generate multiple summary files, by adding custom configuration to **app.config**.

Below, an example app.config file is presented:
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

### Supported summary formatters

Currently, **LightBDD** framework offers following types of **IResultFormatter** implementations, that can be used for summary formatting:
* LightBDD.Results.Formatters.**XmlResultFormatter** ([see example file](https://github.com/Suremaker/LightBDD/blob/master/ExampleSummaryFiles/FeaturesSummary.xml)),
* LightBDD.Results.Formatters.**PlainTextResultFormatter** ([see example file](https://raw.githubusercontent.com/Suremaker/LightBDD/master/ExampleSummaryFiles/FeaturesSummary.txt)),
* LightBDD.Results.Formatters.**HtmlResultFormatter** ([see example file](http://htmlpreview.github.com/?https://github.com/Suremaker/LightBDD/blob/master/ExampleSummaryFiles/FeaturesSummary.html)).

### Example projects using various summary generators

It is possible to browse corresponding example projects to see how summary files are generated:
* [LightBDD.Example](https://github.com/Suremaker/LightBDD/tree/master/LightBDD.Example)
* [LightBDD.Example.AcceptanceTests.NUnit](https://github.com/Suremaker/LightBDD/tree/master/LightBDD.Example.AcceptanceTests.NUnit)
* [LightBDD.Example.AcceptanceTests.MbUnit](https://github.com/Suremaker/LightBDD/tree/master/LightBDD.Example.AcceptanceTests.MbUnit)
* [LightBDD.Example.AcceptanceTests.MsTest](https://github.com/Suremaker/LightBDD/tree/master/LightBDD.Example.AcceptanceTests.MsTest)
* [LightBDD.Example.AcceptanceTests.XUnit](https://github.com/Suremaker/LightBDD/tree/master/LightBDD.Example.AcceptanceTests.XUnit)

### Programmatic customization of summary generation 

Finally it is possible to implement custom feature aggregator, that would collect all feature results, and perform some defined action at the end of test run. The custom aggregator implementation can be assigned to **FeatureCoordinator.Instance.Aggregator** property and the best time to do it is before any tests run.

### Summary generation and NUnit3 Resharper runner

The Resharper NUnit3 runner is currently not honouring working directory, so if the relative paths are used and tests are being run from Visual Studio, all the FeatureSummary files will appear in `\AppData\Local\JetBrains\Installations\ReSharperPlatformVsXX_XXX\` folders.

To eliminate this issue, since *LightBDD 1.7.1* an additional path format is supported, where all the paths starting from tilde `~` will be resolved to `AppDomain.Current.BaseDirectory` making summary files being created in bin folder like before.

The example setting is:
```xml
<add formatter="LightBDD.Results.Formatters.HtmlResultFormatter, LightBDD" output="~\Reports\FeaturesSummary.html"/>
```

Also, since version 1.7.1, the default FeaturesSummary.xml file has path: `~\FeaturesSummary.xml`

_Continue reading: [7. Execution Time Measurement](07-Execution-Time-Measurement)_