Page version: **2.x** / [1.x](Formatting-Parameterized-Steps-(v1.x))

LightBDD supports parameterized methods formatting for:
* [steps](#formatting-rules-for-parameterized-steps),
* [scenarios](#formatting-parameterized-scenarios) (since version 2.2.0).

### Formatting rules for parameterized steps

Parameterized steps are supported with extended step definition syntax for scenarios:
```c#
Runner.RunScenario(

	_ => Given_product_is_available_in_product_storage("wooden desk"),
	_ => Given_product_is_available_in_product_storage("wooden shelf"),
	_ => When_customer_buys_product("wooden desk"),
	_ => When_customer_buys_product("wooden shelf"),
	_ => Then_an_invoice_should_be_sent_to_the_customer(),
	_ => Then_the_invoice_should_contain_product_with_price_of_AMOUNT("wooden desk", 62),
	_ => Then_the_invoice_should_contain_product_with_price_of_AMOUNT("wooden shelf", 37));

/* ... */
private void Given_product_is_available_in_product_storage(string product)
{ /* ... */ }
```

as well as for composite steps (since version 2.2.0):

```c#
private CompositeStep Given_a_product_in_the_basket()
{
	return CompositeStep.DefineNew().AddSteps(
			_ => Given_product_is_in_stock("wooden desk"),
			_ => When_customer_adds_product_to_the_basket("wooden desk"),
			_ => Then_the_product_addition_should_be_successful())
		.Build();
}
```

The step name is formed from step type, step method name and values of passed parameters, where:
* step type is capitalized and put at the beginning,
* step method name is formatted according to standard rules (see [Tests Structure and Conventions](Tests-structure-and-conventions))
* parameter values are converted to string and inserted in quotes into text, according to parameter placement rules described below.

### Parameter placement rules

Rules for parameter value placement in name bases on parameter name and are as follows (first matching rule would be used):
* it will replace first occurrence of variable name written in capital letters (```void Price_is_AMOUNT_dollars(int amount)``` => ```Price is "27" dollars```)
* it will placed after first occurrence of variable name (```void Product_is_in_stock(string product)``` => ```Product "desk" is in stock```)
* it will placed at the end of name (```void Product_is_in_stock(string productId)``` => ```Product is in stock [productId: "ABC123"]```)

### Capturing step parameter values

It is guaranteed that parameter values would be:
* captured just before step execution,
* evaluated only once.

It means that even if passed parameter mutates during steps execution (or during parameter value evaluation), the value displayed on given step name will reflect value passed to step method.

Because of this behavior, none of the parameter values are known until given step is executed, which means that all steps that are not run, will display ```"<?>"``` instead of parameter values.

Below, there is an example plain text feature summary showing this behavior:
```
Scenario: Receiving invoice for products [Ticket-4] - Ignored (25ms)
	Categories: Sales
	Step 1: GIVEN Product "wooden desk" is available in product storage - Passed (<1ms)
	Step 2: AND Product "wooden shelf" is available in product storage - Passed (<1ms)
	Step 3: WHEN Customer buys product "wooden desk" - Passed (<1ms)
	Step 4: AND Customer buys product "wooden shelf" - Passed (<1ms)
	Step 5: THEN An invoice should be sent to the customer - Ignored (1ms)
	Step 6: AND The invoice should contain product "wooden desk" with price of "£62.00" - NotRun
	Step 7: AND The invoice should contain product "wooden shelf" with price of "£37.00" - NotRun
	Details:
		Step 5: Not implemented yet
```

### Formatting parameterized scenarios

Since version 2.2.0, a following list of integrations supports parameterized scenario names:
* LightBDD.NUnit3
* LightBDD.XUnit2
* LightBDD.MsTest2

_Note: The LightBDD.NUnit2 project does not support parameterized scenarios (i.e. scenario name would be rendered like it does not have any parameters)._

The scenario methods are formatted in the same way as parameterized steps, including [parameter value placement rules](#parameter-placement-rules) and [value formatting rules](#formatting-parameter-values).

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

### Formatting parameter values

By default, a value of **ToString()** method is used to display parameter value. The easiest way to make custom type displaying properly is to override this method.

It is also possible to use **FormatAttribute** or more generic **ParameterFormatterAttribute** to control formatting of given parameter.

The **FormatAttribute** allows to specify format string, as presented below:
```c#
void The_invoice_should_contain_product_with_price_of_AMOUNT(
     string product, [Format("{0:£0.00#}")]decimal amount)
{
   /* ... */
}
```
The example output of this step would be:
```
Step 6/7: AND Invoice contains product "wooden desk" with price of "£62.00"
```
If given format is applicable in multiple steps, it is possible to create own attribute deriving from it, like:
```c#
class GbpAttribute : FormatAttribute
{
    public GbpAttribute() : base("{0:£0.00#}") { }
}
/* ... */
void The_invoice_should_contain_product_with_price_of_AMOUNT(
     string product, [Gbp]decimal amount)
{
}
```

The **ParameterFormatterAttribute** class is abstract and allows to create more advanced formatters by overriding it's Format() method. It looks as follows:
```c#
public abstract class ParameterFormatterAttribute : Attribute
{
    public abstract string Format(CultureInfo culture, object parameter);
}
```

The LightBDD.Framework package offers following predefined formatters:

* **FormatAttribute**<br>
  Represents parameter value with custom `string.Format()` format.<br>
  Usage: `void Given_price_is_AMOUNT([Format("{0:£0.00#}")]decimal amount)`

* **FormatBooleanAttribute**<br>
  Represents boolean parameter with specified text corresponding to its value.<br>
  Usage: `void Given_switch_is_STATE([FormatBoolean("on","off")]bool state)`

* **FormatCollectionAttribute**<br>
  Represents parameter implementing `IEnumerable` interface with comma separated values. Allows to customize separator and value formatter.<br>
  Usage: `void Given_colors_are_available([FormatCollection]string[] colors)`

_Continue reading: [Test Progress Notification](Test-Progress-Notification)_