Page version: **2.x** / [1.x](06-Generating-Summary-File-(v1.x))

### Default report generation

After all tests are finished, the feature report files will be created in project output directory (usually bin\debug or bin\release).
By default, "Reports\FeaturesReport.html" and "Reports\FeaturesReport.xml" files would be created.

The HTML report is designed for readability and can be used to present the test outcome to the business.

![](https://raw.githubusercontent.com/wiki/Suremaker/LightBDD/images/scenario_report.png)

The XML report is designed for further machine processing.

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

### Report generation configuration

It is possible to alter default behavior and customize format and location of the reports or even use own reporting mechanism.
The LightBDD configuration mechanism is described in section [11 LightBDD Configuration](11-LightBDD-Configuration).
It is possible to customize report generation with following code:

```c#
configuration
	.ReportWritersConfiguration()
	.Clear()
	.AddFileWriter<PlainTextReportFormatter>("~\\Reports\\FeaturesReport.txt");
```

It is worth to mention that:
* specified directory would be automatically created if does not exist yet,
* the `~` represents `AppContext.BaseDirectory` and it is suggested to use in configured paths, as the test runners may not set current working directory properly.

Please note that `ReportWritersConfiguration` has `Add(IReportWriter)` method allowing to specify custom report writers that not necesarily have to be file related.

### Supported report formatters

Currently, **LightBDD** framework offers following types of **IReportFormatter** implementations, that can be used for report formatting:
* LightBDD.Framework.Reporting.Formatters.**XmlReportFormatter** ([see example file](https://github.com/Suremaker/LightBDD/blob/master/examples/ExampleReports/FeaturesReport.xml)),
* LightBDD.Framework.Reporting.Formatters.**PlainTextReportFormatter** ([see example file](https://github.com/Suremaker/LightBDD/blob/master/examples/ExampleReports/FeaturesReport.txt)),
* LightBDD.Framework.Reporting.Formatters.**HtmlReportFormatter** ([see example file](http://htmlpreview.github.com/?https://github.com/Suremaker/LightBDD/blob/master/examples/ExampleReports/FeaturesReport.html)).

### Example projects using various report generators

Please browse [examples](https://github.com/Suremaker/LightBDD/tree/master/examples) directory to see how example projects generate reports.

### Parameterizing report file output path

It is possible to parameterize the output path of the report to include such information like time when tests were executed.
The parameters of `{name:format}` format can be specified in path, where `name` is parameter name and `format` is a [Format String Component](https://msdn.microsoft.com/en-us/library/txafckwd(v=vs.110).aspx) used by String.Format() method.

Currently, a following parameters are supported by default:

Name | Type | Description
-----|------|------------
CurrentDateTimeUtc|DateTime|equivalent to DateTime.UtcNow 
CurrentDateTime|DateTime|equivalent to DateTime.Now 
TestDateTimeUtc|DateTime|utc date/time when test execution started 
TestDateTime|DateTime|local date/time when test execution started 

Please note that it is possible to configure more parameter types by using **ReportFileWriter** constructor allowing to specify **ReportPathFormatter**.

The example usage of that feature is presented [here](https://github.com/Suremaker/LightBDD/blob/master/examples/LightBDD.Example.AcceptanceTests.NUnit3/ConfiguredLightBddScope.cs).

_Continue reading: [7. Execution Time Measurement](07-Execution-Time-Measurement)_