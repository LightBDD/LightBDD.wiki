### Introduction

**Installing LightBDD**

The easiest way to install LightBDD is to use NuGet Package Manager and select LightBDD version that fit best to the underlying testing framework.
Currently, LightBDD supports integration with [NUnit 2x/3x](http://www.nunit.org/), [MbUnit](https://code.google.com/p/mb-unit/), [MsTest](http://msdn.microsoft.com/en-us/library/ms243147) and [xUnit](http://xunit.github.io/).

![](https://raw.githubusercontent.com/wiki/Suremaker/LightBDD/images/installing_lbdd.gif)

**Converting existing tests to LightBDD**

It is very easy to adapt existing tests written in pure NUnit / MbUnit / MsTest / XUnit frameworks to LightBDD format.
Whole convertion process could be divided into following steps:
* refactoring existing test body into small methods representing Given-When-Then steps,
* changing test class to derive from FeatureFixture (it is the easiest way to get Runner, see [8. FeatureFixture](08-Feature-Fixture) for details),
* wrapping Given-When-Then steps with Runner.RunScenario(),
* adding optional Label and FeatureDetails attributes to enrich execution summary.

![](https://raw.githubusercontent.com/wiki/Suremaker/LightBDD/images/converting_to_lbdd.gif)

**Tracking test execution**

LightBDD framework gives test execution tracking feature for free. When scenarios are executed, their current progress is displayed on console, including information about currently executed step as well as it's status and execution time after step finish. 
Continuous Integration software usually captures and displays output from test runners, which means that scenario execution can be tracked from CI as well - it is very handy feature for longer scenarios.

![](https://raw.githubusercontent.com/wiki/Suremaker/LightBDD/images/running_tests.gif)

**Extending tests**

LightBDD integrates seamlessly with underlying testing framework and .NET, which means that work experience with existing tests is the same like work experience with standard test methods - LightBDD scenarios could be easily extended or refactored with full IDE support.

![](https://raw.githubusercontent.com/wiki/Suremaker/LightBDD/images/extending_tests.gif)

**Generating FeatureSummary reports**

Feature summary files generation is another feature that is available out of box.
By default, all LightBDD scenarios are captured during execution and presented in *FeatureSummary.xml* file that is located in test assembly *bin* folder. However, it is very easy to customize this behavior and add different types of summary files, like plain text or HTML reports - please see [6. Generating Summary File](06-Generating-Summary-File) for details.

![](https://raw.githubusercontent.com/wiki/Suremaker/LightBDD/images/generating_reports.gif)

_Continue reading: [1. Quick Start](01-Quick-Start)_
