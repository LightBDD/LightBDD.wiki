Page version: [3.x](Feature-Fixture) / **2.x** / [1.x](Feature-Fixture-(v1.x))

The **FeatureFixture** class is a recommended class to be used for feature tests.

Its implementation is slightly different between integration projects (depending on test framework nature), but in general it's responsibility is to:
* provide **IBddRunner** instance, that would be used to run scenarios for given test class,
* annotate the test class with **FeatureFixtureAttribute** to indicate that class contains LightBDD scenarios (it is required by NUnit3 and XUnit2 integration and optional for MsTest2 one),
* dispose the underlying feature runner instance after all tests belonging for the class have finished (NUnit3),
* provide helper properties like TestOutput in XUnit2.

It is possible to write tests without usage of this class.
In order to do that, please check **FeatureFixture** implementation for specific test framework and repeat it in the test class:
* [LightBDD.NUnit2/FeatureFixture.cs](https://github.com/LightBDD/LightBDD/blob/2.x/src/LightBDD.NUnit2/FeatureFixture.cs),
* [LightBDD.NUnit3/FeatureFixture.cs](https://github.com/LightBDD/LightBDD/blob/2.x/src/LightBDD.NUnit3/FeatureFixture.cs),
* [LightBDD.MsTest2/FeatureFixture.cs](https://github.com/LightBDD/LightBDD/blob/2.x/src/LightBDD.MsTest2/FeatureFixture.cs),
* [LightBDD.XUnit2/FeatureFixture.cs](https://github.com/LightBDD/LightBDD/blob/2.x/src/LightBDD.XUnit2/FeatureFixture.cs),
* [LightBDD.Fixie2/FeatureFixture.cs](https://github.com/LightBDD/LightBDD/blob/2.x/src/LightBDD.Fixie2/FeatureFixture.cs).

Please note that it is possible to install class templates and project templates from [Visual Studio Gallery](https://visualstudiogallery.msdn.microsoft.com/99be2036-a6b3-462c-9111-3ca31a317da2).

_Continue reading: [Step Comments](Step-Comments-(v2.x))_