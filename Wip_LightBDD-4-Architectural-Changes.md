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
flowchart LR
subgraph net[IDE/vstest]
Disco[discover phase]
Execute[execute phase]
end
subgraph tf[test framework]
Disco_tests[discover tests] --> Disco_scen[discover Adding_numbers #1/#2]
Execute_tests[execute tests] --> Order[order tests] --> parallelize --> if[instantiate fixture #1] --> run_an[run Adding_numbers #2]
end
subgraph lb[LightBDD]
run_sc[RunScenarioAsync #3]
end
Disco --> Disco_tests
Execute --> Execute_tests
run_an --> run_sc
style net fill:#966
style tf fill:#669
style lb fill:#696
```

With `LightBDD 4` the execution pipeline has been reimplemented to give LightBDD control over the test discovery and orchestration of the execution.

```mermaid
flowchart LR
subgraph net[IDE/vstest]
Disco[discover phase]
Execute[execute phase]
end
subgraph tf[test framework]
Disco_tests[discover tests]
Execute_tests[execute tests]
end
subgraph lb[LightBDD]
Disco_scen[discover Adding_numbers #1/#2]
Order[order tests] --> parallelize --> if[instantiate fixture #1] --> run_an[run Adding_numbers #2] --> run_sc[RunScenarioAsync]
end
Disco --> Disco_tests
Disco_tests --> Disco_scen
Execute --> Execute_tests
Execute_tests --> Order
style net fill:#966
style tf fill:#669
style lb fill:#696
```

With this change the underlying test framework integration was reduced to orchestrate communication with IDE/dotnet or plugins such as resharper. 



As underlying test framework role is minimal now, the xunit has been selected as sole integration implementation because it is most customizable and most widely used comparing to other frameworks.