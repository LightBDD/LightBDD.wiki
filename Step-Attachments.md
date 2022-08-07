Page version: **3.x**

With LightBDD 3.5.0 it is possible to add file attachments to the step by using **StepExecution.Current.AttachFile()** method.
The usage of mentioned method is valid only in the scope of the test step, otherwise, an exception will be thrown.

The method provides `IFileAttachmentsManager` via its lambda parameter which allows creating a named attachment with content originating from one of the following sources:
* **file**: by using `CreateFromFile()` method,
* **stream**: by using `CreateFromStream()` method,
* **byte array**: by using `CreateFromData()` method,
* **text**: by using `CreateFromText()` method.

Example usage:
```c#
private async Task When_user_requests_an_invoice()
{
    _invoiceContent = GenerateInvoice();
    await StepExecution.Current.AttachFile(
        m => m.CreateFromText("invoice", "txt", _invoiceContent, Encoding.UTF8));
}
```

The attached files are reported during test execution, i.e.:

```
SCENARIO: Requesting new invoice
  STEP 1/5: GIVEN a user "Bob Kowalski"...
  STEP 1/5: GIVEN a user "Bob Kowalski" (Passed after 5ms)
  STEP 2/5: AND user bought product "pencil" for price "£0.10"...
  STEP 2/5: AND user bought product "pencil" for price "£0.10" (Passed after <1ms)
  STEP 3/5: AND user bought product "notebook" for price "£10.00"...
  STEP 3/5: AND user bought product "notebook" for price "£10.00" (Passed after <1ms)
  STEP 4/5: WHEN user requests an invoice...
  STEP 4/5: 🔗invoice: C:\examples\LightBDDAttachments\LightBDDAttachments\bin\Debug\net5\Reports\22-08-07_14_06_31\fce205aa-d00c-4d1a-887a-2aadb4f2f6cb.txt
  STEP 4/5: WHEN user requests an invoice (Passed after 5ms)
  STEP 5/5: THEN invoice is generated...
  STEP 5/5: THEN invoice is generated (Passed after <1ms)
```

The file attachments are also included in the reports:
[[images/example-file-attachment.png]]

## Configuration

The file attachments are placed by default in `~\\Reports` directory (where `~` corresponds to `AppContext.BaseDirectory`).  

The storage location can be changed in [LightBDD configuration](LightBDD-Configuration) by calling `configuration.ReportWritersConfiguration().UpdateFileAttachmentsManager()`.  
*Note: Please note that the path of file attachments and reports should be placed in the same folder for attachments to be resolved from report files*

The following example presents the re-configuration of the reports and attachment files to be placed in the `Reports` folder and subfolder containing the time of test execution, like: `Reports\\22-07-08_13_29_38`:

```c#
protected override void OnConfigure(LightBddConfiguration configuration)
{
    var reportsDirectoryPath = $"~\\Reports\\{DateTimeOffset.UtcNow:yy-MM-dd_HH_mm_ss}";

    configuration.ReportWritersConfiguration()
        .UpdateFileAttachmentsManager(new FileAttachmentsManager(reportsDirectoryPath))
        .Clear()
        .AddFileWriter<HtmlReportFormatter>($"{reportsDirectoryPath}\\FeaturesReport.html");
}
```

## Example usages

### Simple usage within the scenario step

The example projects have been updated to present file attachments. Please see [Example.LightBDD.NUnit3/Features/Customer_journey.Steps.cs](https://github.com/LightBDD/LightBDD/blob/master/examples/Example.LightBDD.NUnit3/Features/Customer_journey.Steps.cs#L19) for details.

### Using file attachments with step decorators

The LightBDD.AcceptanceTests project uses a step decorator to take a snapshot of the browser screen when the Selenium scenario fails.
The example of the step decorator can be found here: [LightBDD.AcceptanceTests/Helpers/ScreenshotCaptureOnFailure.cs](https://github.com/LightBDD/LightBDD/blob/master/test/LightBDD.AcceptanceTests/Helpers/ScreenshotCaptureOnFailure.cs)

The decorator is enabled for all scenarios in LightBDD configuration here: [LightBDD.AcceptanceTests/ConfiguredLightBddScopeAttribute.cs#L29](https://github.com/LightBDD/LightBDD/blob/master/test/LightBDD.AcceptanceTests/ConfiguredLightBddScopeAttribute.cs#L29)

_Continue reading: [Extending test behavior](Extending-test-behavior)_