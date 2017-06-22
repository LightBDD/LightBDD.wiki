### LightBDD 2.2.0

#### 1. Capturing scenario parameters

The `LightBDD.NUnit3`, `LightBDD.XUnit2` and `LightBDD.MsTest2` integrations captures now scenario method parameters, including them in execution progress as well as in reports. The parameters are formatted in exactly same way as in step methods.

Example code:
```c#
[Scenario]
[TestCase(2, 3)]
[TestCase(3, -2)]
public void Adding_X_to_Y(int x, int y)
{
    Runner.RunScenario(
        _ => Given_a_calculator(),
        _ => When_I_add_X_to_Y(x, y),
        _ => Then_the_result_should_be_Z(x + y));
}
```

Example output:
```
SCENARIO: Adding "2" to "3"
  STEP 1/3: GIVEN a calculator...
  STEP 1/3: GIVEN a calculator (Passed after 11ms)
  STEP 2/3: WHEN I add "2" to "3"...
  STEP 2/3: WHEN I add "2" to "3" (Passed after <1ms)
  STEP 3/3: THEN the result should be "5"...
  STEP 3/3: THEN the result should be "5" (Passed after <1ms)
  SCENARIO RESULT: Passed after 92ms

SCENARIO: Adding "3" to "-2"
  STEP 1/3: GIVEN a calculator...
  STEP 1/3: GIVEN a calculator (Passed after <1ms)
  STEP 2/3: WHEN I add "3" to "-2"...
  STEP 2/3: WHEN I add "3" to "-2" (Passed after <1ms)
  STEP 3/3: THEN the result should be "1"...
  STEP 3/3: THEN the result should be "1" (Passed after <1ms)
  SCENARIO RESULT: Passed after 9ms
```

#### 2. Relaxed rules about step lambda parameter names

Since this version, all single character lambda parameter names would be ignored from rendering in step names (while in previous versions only `_` was treated as special name to be ignored).

Any other lambda parameter names would be still used to render as step types.

#### 3. Better async support

The methods such as `Runner.RunScenarioAsync()` or `Runner.RunScenarioActionsAsync()` are now explicitly async which makes compiler suggesting that they should be awaited.