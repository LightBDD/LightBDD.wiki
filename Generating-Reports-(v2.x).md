Page version: [3.x](Generating-Reports) / **2.x** / [1.x](Generating-Reports-(v1.x))

* [Default report generation](#default-report-generation)
* [Report generation configuration](#report-generation-configuration)
* [Supported report formatters](#supported-report-formatters)
* [Example projects using various report generators](#example-projects-using-various-report-generators)
* [Parameterizing report file output path](#parameterizing-report-file-output-path)
* [Post-processing generated reports](#post-processing-generated-reports)

## Default report generation

After all tests are finished, the feature report files will be created in project output directory (usually bin\debug or bin\release).
By default, "Reports\FeaturesReport.html" and "Reports\FeaturesReport.xml" files will be created (or "Reports/FeaturesReport.html" and "Reports/FeaturesReport.xml" on Unix systems).

The HTML report is designed for readability and can be used to present the test outcome to the business.

![](https://raw.githubusercontent.com/wiki/LightBDD/LightBDD/images/scenario_report.png)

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

## Report generation configuration

It is possible to alter default behavior and customize format and location of the reports or even use own reporting mechanism.
The LightBDD configuration mechanism is described in [LightBDD Configuration](LightBDD-Configuration-(v2.x)) section.
It is possible to customize report generation with following code:

```c#
configuration
	.ReportWritersConfiguration()
	.Clear()
	.AddFileWriter<PlainTextReportFormatter>("~\\Reports\\FeaturesReport.txt");
```

It is worth to mention that:
* the relative paths are resolved against working directory **at startup** of the LightBDD tests,
* (since version 2.4.2) the paths starting with root directory will be expanded with working directory drive under Windows (i.e. `\temp\output.html` will be resolved to `d:\temp\output.html` if the working directory drive letter is `d:\`),
* (since version 2.4.2) the UNC paths (i.e. `\\machine\directory\file.html`) are preserved,
* the absolute paths are preserved (since version 2.4.2 on UNIX systems),
* the `~` represents `AppContext.BaseDirectory` and it is suggested to use in configured paths, as the test runners may not set current working directory properly.

Finally, the specified directory will be automatically created if does not exist yet.

Please note that `ReportWritersConfiguration` has `Add(IReportWriter)` method allowing to specify custom report writers that not necessarily have to be file related.

## Supported report formatters

Currently, **LightBDD** framework offers following types of **IReportFormatter** implementations, that can be used for report formatting:
* LightBDD.Framework.Reporting.Formatters.**XmlReportFormatter** ([see example file](https://github.com/LightBDD/LightBDD/blob/2.x/examples/ExampleReports/FeaturesReport.xml)),
* LightBDD.Framework.Reporting.Formatters.**PlainTextReportFormatter** ([see example file](https://github.com/LightBDD/LightBDD/blob/2.x/examples/ExampleReports/FeaturesReport.txt)),
* LightBDD.Framework.Reporting.Formatters.**HtmlReportFormatter** ([see example file](http://htmlpreview.github.com/?https://github.com/LightBDD/LightBDD/blob/2.x/examples/ExampleReports/FeaturesReport.html)).

## Example projects using various report generators

Please browse [examples](https://github.com/LightBDD/LightBDD/tree/2.x/examples) directory to see how example projects generate reports.

## Parameterizing report file output path

It is possible to parameterize the output path of the report to include such information like time when tests were executed.
The parameters of `{name:format}` format can be specified in path, where `name` is parameter name and `format` is a [Format String Component](https://msdn.microsoft.com/en-us/library/txafckwd(v=vs.110).aspx) used by String.Format() method.

Currently, a following parameters are supported by default:

Name | Type | Description
-----|------|------------
CurrentDateTimeUtc|DateTime|equivalent to DateTime.UtcNow 
CurrentDateTime|DateTime|equivalent to DateTime.Now 
TestDateTimeUtc|DateTime|UTC date/time when test execution started 
TestDateTime|DateTime|local date/time when test execution started 

Please note that it is possible to configure more parameter types by using **ReportFileWriter** constructor allowing to specify **ReportPathFormatter**.

The example usage of that feature is presented [here](https://github.com/LightBDD/LightBDD/blob/2.x/examples/Example.LightBDD.NUnit3/ConfiguredLightBddScopeAttribute.cs).

## Post-processing generated reports

The reports are generated during LightBDD engine disposal which happens after `LightBddScopeAttribute.OnTearDown()` method is executed (in the integrations having such class - see [LightBDD Configuration](LightBDD-Configuration-(v2.x)) for details).
It means that `LightBddScopeAttribute.OnTearDown()` cannot be used to post-process the generated reports.

As of LightBDD version 2.3.X, if generated reports have to be post-processed (for example sent via email), there are 2 methods to do it:
* process test reports as a separate build script step, after test process is finished,
* implement a custom decorating proxy `IReportWriter` report writer that delegates report creation to injected writers and process reports produced by them.

Example custom writer:

```c#
class MyEmailingReporter : IReportWriter
{
    private readonly ReportFileWriter[] _writers;

    public MyEmailingReporter(params ReportFileWriter[] writers)
    {
        _writers = writers;
    }
    public void Save(params IFeatureResult[] results)
    {
        foreach (var writer in _writers)
            writer.Save(results);

        SendEmail(_writers.Select(x => x.FullOutputPath).ToArray());
    }

    private void SendEmail(string[] attachmentPaths)
    {
        // send email
    }
}
```

Example registration:
```c#
protected override void OnConfigure(LightBddConfiguration configuration)
{
    configuration
        .ReportWritersConfiguration()
        .Clear() // remove defaults
        .Add(new MyEmailingReporter(
            new ReportFileWriter(new HtmlReportFormatter(), "~\\Reports\\HtmlReport.html"),
            new ReportFileWriter(new XmlReportFormatter(), "~\\Reports\\XmlReport.xml")
            ));
}
```

_Continue reading: [Execution Time Measurement](Execution-Time-Measurement-(v2.x))_