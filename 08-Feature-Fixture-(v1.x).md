Page version: [2.x](08-Feature-Fixture) / **1.x**

The **[FeatureFixture](https://github.com/Suremaker/LightBDD/blob/master/LightBDD.NUnit/FeatureFixture.cs)** class is a recommended class to be used for feature tests.

Its implementation is slightly different in different integration projects (depending on test framework nature), but in general it's responsibility is to:
* provide **BDDRunner** instance, that would be used to run scenarios,
* provide **CreateProgressNotifier()** virtual method, that can be overriden in order to redefine progress notifier instance used by runner,
* collect runner results and passe them to **FeatureCoordinator**,

It is possible to write tests without usage of this class.
In order to do that, please use **LightBDD: Standalone Feature Test Class** template to create tests without it (located in [Item Templates folder](https://github.com/Suremaker/LightBDD/tree/master/Templates/ItemTemplates)), or check one of specific implementations:
* [LightBDD.NUnit/FeatureFixture.cs](https://github.com/Suremaker/LightBDD/blob/master/LightBDD.NUnit/FeatureFixture.cs),
* [LightBDD.NUnit3/FeatureFixture.cs](https://github.com/Suremaker/LightBDD/blob/master/LightBDD.NUnit3/FeatureFixture.cs),
* [LightBDD.MbUnit/FeatureFixture.cs](https://github.com/Suremaker/LightBDD/blob/master/LightBDD.MbUnit/FeatureFixture.cs),
* [LightBDD.MsTest/FeatureFixture.cs](https://github.com/Suremaker/LightBDD/blob/master/LightBDD.MsTest/FeatureFixture.cs),
* [LightBDD.XUnit/FeatureFixture.cs](https://github.com/Suremaker/LightBDD/blob/master/LightBDD.XUnit/FeatureFixture.cs).

Please note that all the test class templates and template projects can be installed via [Visual Studio Gallery](https://visualstudiogallery.msdn.microsoft.com/99be2036-a6b3-462c-9111-3ca31a317da2) as well (currently there is support for Visual Studio 2013 only).

_Continue reading: [9. Step Comments](09-Step-Comments-(v1.x))_