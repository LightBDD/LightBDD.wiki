## Execution Pipeline

To describe execution pipeline changes, let's see the following example first:

```c#
public class Calculator_feature : FeatureFixture //#1
{
   [Scenario]
   public async Task Adding_numbers() //#2
   {
      await Runner.RunScenarioAsync( //#3
         _ => Given_a_calculator(),
         _ => When_X_is_added_to_Y(3, 5),
         _ => Then_the_result_should_be_RESULT(8)
      );
   }
}
```

The execution pipeline in `LightBDD 3` is handled mainly by the underlying test framework(s) with LightBDD taking over at `RunScenarioAsync()` stage to perform scenario and step execution. With this approach the instantiation of the fixture class, scheduling and execution of scenario method (including parameterization) is managed by the underlying frameworks and differs between unit, xunit, mstest and fixie.

```mermaid
flowchart TB
subgraph net[IDE/vstest]
direction LR
disco[discover phase]
execute[execute phase]
end
subgraph tf[Test framework]
disco_tests[discover tests] ==> disco_fixtures[discover test classes #1] ==> disco_scens[discover test methods #2]
execute_tests[execute tests] --for each test--> inst_f[instantiate test class #1] --> run_tst[run test method #2]
end
subgraph lb[LightBDD]
run_sc[RunScenarioAsync #3]
end
disco ==> disco_tests
execute ==> execute_tests
run_tst --> run_sc
style net fill:#966
style tf fill:#669
style lb fill:#696
```

With `LightBDD 4` the execution pipeline has been reimplemented to give LightBDD control over the test discovery and orchestration of the execution.

```mermaid
flowchart TB
subgraph net[IDE/vstest]
direction LR
disco[discover phase]
execute[execute phase]
end
subgraph tf[Test framework]
disco_tests[discover tests]
execute_tests[execute tests] 
end
subgraph lb[LightBDD]
disco_fixtures[discover test classes #1] ==> disco_scens[discover test methods #2]
orchestrate_tests[orchestrate test execution] --for each test--> inst_f[instantiate test class #1] --> run_tst[run test method #2] --> run_sc[RunScenarioAsync #3]
end
disco ==> disco_tests
disco_tests ==> disco_fixtures
execute ==> execute_tests
execute_tests ==> orchestrate_tests
style net fill:#966
style tf fill:#669
style lb fill:#696
```

With this change the underlying test framework integration was reduced to orchestrate communication with IDE/dotnet or plugins such as resharper. 



As underlying test framework role is minimal now, the xunit has been selected as sole integration implementation because it is most customizable and most widely used comparing to other frameworks.