Page version: [3.x](LightBDD-Configuration) / **2.x**

* [LightBDD Configuration](#lightbdd-configuration)
  * [LightBDD.NUnit3 configuration](#lightbddnunit3-configuration)
  * [LightBDD.NUnit2 configuration](#lightbddnunit2-configuration)
  * [LightBDD.XUnit2 configuration](#lightbddxunit2-configuration)
  * [LightBDD.MsTest2 configuration](#lightbddmstest2-configuration)
  * [LightBDD.Fixie2 configuration](#lightbddfixie2-configuration)
* [Configurable LightBDD features](#configurable-lightbdd-features)

## LightBDD Configuration

The LightBDD configuration mechanism has been changed in LightBDD 2.x to configuration in code.
The concept of LightBDD scope has been introduced to explicitly control when LightBDD should initialize and cleanup, where:
* LightBDD scope initialization has to happen before any tests being executed,
* LightBDD scope cleanup has to happen after all tests being executed.

The LightBDD configuration happens now during LightBDD scope initialization and `LightBddConfiguration` class is used in this process. 

Due to the different nature of underlying test frameworks, the LightBDD scope definition looks different, however in all cases it is possible to get access to `LightBddConfiguration` instance.

The below examples shows how to configure LightBDD integrated with different runners.

### LightBDD.NUnit3 configuration

```c#
using LightBDD.Core.Configuration;
using Example.LightBDD.NUnit3;
using LightBDD.Framework.Reporting.Configuration;
using LightBDD.Framework.Reporting.Formatters;
using LightBDD.NUnit3;

[assembly: ConfiguredLightBddScope] // the configured scope is applied on assembly

namespace Example.LightBDD.NUnit3
{
    class ConfiguredLightBddScopeAttribute : LightBddScopeAttribute
    {
        protected override void OnConfigure(LightBddConfiguration configuration)
        {
            // some example customization of report writers
            configuration
                .ReportWritersConfiguration()
                .AddFileWriter<PlainTextReportFormatter>("~\\Reports\\FeaturesReport.txt");
        }

        protected override void OnSetUp()
        {
            // additional code that has to be run before any LightBDD tests
        }

        protected override void OnTearDown()
        {
            // additional code that has to be run after all LightBDD tests
        }
    }
}
```

Note: Please note that `OnSetUp()` / `OnTearDown()` methods can be overridden to run additional code before any tests or after all tests are executed. It is worth to note that `OnTearDown()` method is executed *before* any reports are generated. 

### LightBDD.NUnit2 configuration

```c#
using LightBDD.Core.Configuration;
using Example.LightBDD.NUnit3;
using LightBDD.Framework.Reporting.Configuration;
using LightBDD.Framework.Reporting.Formatters;
using LightBDD.NUnit2;

[assembly: ConfiguredLightBddScope] // the configured scope is applied on assembly

namespace Example.LightBDD.NUnit2
{
    class ConfiguredLightBddScopeAttribute : LightBddScopeAttribute
    {
        protected override void OnConfigure(LightBddConfiguration configuration)
        {
            // some example customization of report writers
            configuration
                .ReportWritersConfiguration()
                .AddFileWriter<PlainTextReportFormatter>("~\\Reports\\FeaturesReport.txt");
        }

        protected override void OnSetUp()
        {
            // additional code that has to be run before any LightBDD tests
        }

        protected override void OnTearDown()
        {
            // additional code that has to be run after all LightBDD tests
        }
    }
}
```

Note: Please note that `OnSetUp()` / `OnTearDown()` methods can be overridden to run additional code before any tests or after all tests are executed. It is worth to note that `OnTearDown()` method is executed *before* any reports are generated.

### LightBDD.XUnit2 configuration

```c#
using LightBDD.Core.Configuration;
using Example.LightBDD.XUnit2;
using LightBDD.Framework.Reporting.Configuration;
using LightBDD.Framework.Reporting.Formatters;
using LightBDD.XUnit2;

[assembly: ConfiguredLightBddScope] // the configured scope is applied on assembly

namespace Example.LightBDD.XUnit2
{
    class ConfiguredLightBddScopeAttribute : LightBddScopeAttribute
    {
        protected override void OnConfigure(LightBddConfiguration configuration)
        {
            // some example customization of report writers
            configuration
                .ReportWritersConfiguration()
                .AddFileWriter<PlainTextReportFormatter>("~\\Reports\\FeaturesReport.txt");
        }

        protected override void OnSetUp()
        {
            // additional code that has to be run before any LightBDD tests
        }

        protected override void OnTearDown()
        {
            // additional code that has to be run after all LightBDD tests
        }
    }
}
```

Note: Please note that `OnSetUp()` / `OnTearDown()` methods can be overridden to run additional code before any tests or after all tests are executed. It is worth to note that `OnTearDown()` method is executed *before* any reports are generated.

### LightBDD.MsTest2 configuration

```c#
using LightBDD.Core.Configuration;
using LightBDD.Framework.Reporting.Configuration;
using LightBDD.Framework.Reporting.Formatters;
using LightBDD.MsTest2;
using Microsoft.VisualStudio.TestTools.UnitTesting;

namespace Example.LightBDD.MsTest2
{
    [TestClass] // please note that [TestClass] attribute is required here
    public class LightBddIntegration
    {
        // the scope is initialized and cleaned-up explicitly by methods annotated with [AssemblyInitialize] / [AssemblyCleanup] attributes.
        [AssemblyInitialize]
        public static void Setup(TestContext testContext) { LightBddScope.Initialize(OnConfigure); }

        [AssemblyCleanup]
        public static void Cleanup() { LightBddScope.Cleanup(); }

        private static void OnConfigure(LightBddConfiguration configuration)
        {
            // some example customization of report writers
            configuration
                .ReportWritersConfiguration()
                .Clear()
                .AddFileWriter<PlainTextReportFormatter>("~\\Reports\\FeaturesReport.txt");
        }
    }
}
```

### LightBDD.Fixie2 configuration

```c#
using LightBDD.Core.Configuration;
using LightBDD.Fixie2;
using LightBDD.Framework.Reporting.Configuration;
using LightBDD.Framework.Reporting.Formatters;

namespace Example.LightBDD.Fixie2
{
    internal class ConfiguredLightBddScope : LightBddScope
    {
        protected override void OnConfigure(LightBddConfiguration configuration)
        {
            configuration
                .ReportWritersConfiguration()
                .AddFileWriter<PlainTextReportFormatter>("~\\Reports\\FeaturesReport.txt");
        }

        protected override void OnSetUp()
        {
            // additional code that has to be run before any LightBDD tests
        }

        protected override void OnTearDown()
        {
            // additional code that has to be run after all LightBDD tests
        }
    }
}
```

## Configurable LightBDD features

* **ReportWritersConfiguration()**<br>
  Namespace: *LightBDD.Framework.Reporting.Configuration*<br>
  Allows to configure reports that will be generated after all tests (described in [Generating Reports](Generating-Reports-(v2.x)) section).

* **CultureInfoProviderConfiguration()**<br>
  Namespace: *LightBDD.Core.Configuration*<br>
  Allows to configure culture that would be used to render feature/scenario/steps details.

* **StepTypeConfiguration()**<br>
  Namespace: *LightBDD.Core.Configuration*<br>
  Allows to configure predefined step types and repeated step replacement (described in [Scenario Steps Definition](Scenario-Steps-Definition-(v2.x)#Steps-auto-grouping) section).
  Since version 2.2.0 it allows also to specify a method determining if given lambda parameter name should be used as step type or not.

* **ExecutionExtensionsConfiguration()**<br>
  Namespace: *LightBDD.Core.Configuration*<br>
  Allows to enable additional LightBDD extensions for scenario and step execution (described in [Extending test behavior](Extending-test-behavior-(v2.x)) section).

* **ExceptionHandlingConfiguration()**<br>
  Namespace: *LightBDD.Core.Configuration*<br>
  Availability: since version 2.2.0
  Allows to configure what failure scenario/step details are captured.

* **FeatureProgressNotifierConfiguration()**<br>
  Namespace: *LightBDD.Framework.Notification.Configuration*<br>
  Allows to configure feature progress notification (described in [Test Progress Notification](Test-Progress-Notification-(v2.x)) section).

* **NameFormatterConfiguration()**<br>
  Namespace: *LightBDD.Framework.Formatting.Configuration*<br>
  Allows to configure feature/scenario/step name formatting.

* **ValueFormattingConfiguration()**<br>
  Namespace: *LightBDD.Core.Configuration*<br>
  Availability: since version 2.3.0
  Allows to configure default formatters used to format scenarios/step parameters.

* **DependencyContainerConfiguration()**<br>
  Namespace: *LightBDD.Core.Configuration*<br>
  Availability: since version 2.4.0
  Allows to configure DI container used by LightBDD (described in [DI Containers](DI-Containers-(v2.x)) section).

_Continue reading: [Visual Studio Extensions](Visual-Studio-Extensions-(v2.x))_