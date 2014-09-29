### Test classes structure

**LightBDD** is based on the [NUnit](http://www.nunit.org/) framework which makes it very easy to adapt.

TestFixture classes are treated as **Features**, where
* class name corresponds to *feature name*,
* [FeatureDescription] attribute (or implementation specific like NUnit/MbUnit [Description] attribute) applied on class corresponds to *feature description* (*narration*),
* [Label] attribute applied on class can be used to correlate feature with *ticket number*.

Test methods are treated as **Scenarios**, where
* the method name corresponds to *scenario name*,
* [Label] attribute applied on method can be used to correlate scenario with *ticket number*.

The test method body is a single call to **BDDRunner.RunScenario()** with list of methods to execute in specified order, which are treated as **Steps**, where:
* method name corresponds to *step name*.

### Conventions

**Acceptance tests definition and implementation separation**

An important convention in **LightBDD** is that acceptance tests are divided into two separate files:
* acceptance tests definition part containing easy to read scenarios,
* implementation part containing scenario test implementation.
With it, all tests written with **LightBDD** would be easy to read even by people who are not experts in writing code and to maintain by developers.

**Steps behavior**

Steps behavior is interpreted as following:
* if all steps exit without exception, the scenario finishes with status **passed**,
* if a given step has **Assert.Ignore()** or **Assert.Inconclusive()**, other steps are not executed and the scenario finishes with status **ignored**,
* if a given step throws any exception, other steps are not executed and scenario finishes with status **failed**.

**Naming convention**

The **naming convention** for all names used by **LightBDD** is that the `_` character is replaced with *white space* - for more details see [NameFormatter](https://github.com/Suremaker/LightBDD/blob/master/LightBDD/Naming/NameFormatter.cs).

**Partial classes and private step methods**

It is suggested to use partial classes and private step methods over other ways of separating test definition and it's implementation, because it simplifies tests maintenance in future. If after requirements change some of steps become not used anymore, VisualStudio (or Resharper) will help developers with keeping test code clean, by indicating unused methods.

_Continue reading: 3. [Test Progress Notification](Test-Progress-Notification)_