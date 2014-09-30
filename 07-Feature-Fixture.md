The **[FeatureFixture](https://github.com/Suremaker/LightBDD/blob/master/LightBDD.NUnit/FeatureFixture.cs)** class is a recommended class to be used for feature tests.

It's responsibility is to:
* provide **BDDRunner** instance, created on **FixtureSetUp()**,
* collect runner results and passes them to **FeatureCoordinator** on **FixtureTearDown()**,
* provide **CreateProgressNotifier()** virtual method, that can be overriden in order to redefine progress notifier instance used by runner.

It is possible to write tests without usage of this class.
Please use **LightBDD: Standalone Feature Test Class** template to create tests without it, or check [LightBDD.NUnit/FeatureFixture](https://github.com/Suremaker/LightBDD/blob/master/LightBDD.NUnit/FeatureFixture.cs) or [LightBDD.MbUnit/FeatureFixture](https://github.com/Suremaker/LightBDD/blob/master/LightBDD.MbUnit/FeatureFixture.cs) source file.