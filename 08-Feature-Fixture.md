The **[FeatureFixture](https://github.com/Suremaker/LightBDD/blob/master/LightBDD.NUnit/FeatureFixture.cs)** class is a recommended class to be used for feature tests.

Its implementation is slightly different in different integration projects (depending on test framework nature), but in general it's responsibility is to:
* provide **BDDRunner** instance, that would be used to run scenarios,
* provide **CreateProgressNotifier()** virtual method, that can be overriden in order to redefine progress notifier instance used by runner,
* collect runner results and passe them to **FeatureCoordinator**,

It is possible to write tests without usage of this class.
In order to do that, please use **LightBDD: Standalone Feature Test Class** template to create tests without it (located in [Item Templates folder](https://github.com/Suremaker/LightBDD/tree/master/Templates/ItemTemplates)), or check one of specific implementations:
* [LightBDD.NUnit/FeatureFixture.cs](https://github.com/Suremaker/LightBDD/blob/master/LightBDD.NUnit/FeatureFixture.cs),
* [LightBDD.MbUnit/FeatureFixture.cs](https://github.com/Suremaker/LightBDD/blob/master/LightBDD.MbUnit/FeatureFixture.cs),
* [LightBDD.MsTest/FeatureFixture.cs](https://github.com/Suremaker/LightBDD/blob/master/LightBDD.MsTest/FeatureFixture.cs),
* [LightBDD.XUnit/FeatureFixture.cs](https://github.com/Suremaker/LightBDD/blob/master/LightBDD.XUnit/FeatureFixture.cs).

_Continue reading: [9. Step Comments](09-Step-Comments)_