Page version: [3.x](Formatting-Parameterized-Steps) / **2.x** / [1.x](Formatting-Parameterized-Steps-(v1.x))

* [Formatting rules for parameterized steps](#formatting-rules-for-parameterized-steps)
  * [Parameter placement rules](#parameter-placement-rules)
  * [Capturing step parameter values](#capturing-step-parameter-values)
* [Formatting parameterized scenarios](#formatting-parameterized-scenarios)
* [Formatting parameter values](#formatting-parameter-values)
  * [Formatting with ToString method](#formatting-with-tostring-method)
  * [Formatting with ISelfFormattable](#formatting-with-iselfformattable)
  * [Formatting with FormatAttribute](#formatting-with-formatattribute)
  * [Formatting with (pre)configured formatters](#formatting-with-preconfigured-formatters)

LightBDD supports parameterized methods formatting for:
* [steps](#formatting-rules-for-parameterized-steps),
* [scenarios](#formatting-parameterized-scenarios) (since version 2.2.0).

## Formatting rules for parameterized steps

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
* step method name is formatted according to standard rules (see [Tests Structure and Conventions](Tests-structure-and-conventions-(v2.x)))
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

## Formatting parameterized scenarios

Since version 2.2.0, a following list of integrations supports parameterized scenario names:
* LightBDD.NUnit3
* LightBDD.XUnit2
* LightBDD.MsTest2

_Note: The LightBDD.NUnit2 project does not support parameterized scenarios (i.e. scenario name will be rendered like it does not have any parameters)._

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

## Formatting parameter values

LightBDD offers various ways to format parameter values, including:
* [ToString method](#formatting-with-tostring-method),
* [ISelfFormattable interface](#formatting-with-iselfformattable),
* [FormatAttribue](#formatting-with-formatattribute),
* [(Pre)configured formatters](#formatting-with-preconfigured-formatters)

The rules for picking a valid formatter for given parameter value are following:
1. if value is null, it is formatted as `<null>`, otherwise
2. all attributes that are applied on the parameter declaration and extend `ParameterFormatterAttribute` are sorted by `Order` property and first matching is used (based on `CanFormat()` method), otherwise
3. if type implements `ISelfFormattable`, it is used then, otherwise
4. matching strict formatter is used if defined in `ValueFormattingConfiguration`, otherwise,
5. the first matching general formatter that is defined in `ValueFormattingConfiguration` is used (they are evaluated in registration order), otherwise
6. value is formatted with `string.Format()` method.

Please also note that since version 2.3.0, there are default formatters registered globally for:
* dictionaries,
* collections,

where their default behaviour can be customized with [(Pre)configured formatters](#formatting-with-preconfigured-formatters).

### Formatting with ToString method
The easiest way to make custom type displaying proper text when it is used as a scenario/step parameter is to override it's **ToString**() method.

Sample code:
```c#
class MyParameter
{
    public override string ToString()
    {
        return "my parameter value";
    }
}

/* ... */

void Given_parameter(MyParameter parameter) { /* ... */ }
```

Sample output:
```
Step 1/2: GIVEN parameter "my parameter value"
```

### Formatting with ISelfFormattable
Available since version 2.3.0.

If parameter type requires more complex formatting than just overriding `ToString`() method, it is possible to implement `LightBDD.Core.Formatting.Values.ISelfFormattable` interface and get access to `IValueFormattingService` interface offering:
* `CultureInfo GetCultureInfo()` method providing [configured culture info](LightBDD-Configuration-(v2.x)#configurable-lightbdd-features) instance that should be used for formatting value,
* `string FormatValue(object value)` method allowing to format properties/fields of the formatted class with other configured formatters.

### Formatting with FormatAttribute

LightBDD allows also to customize how parameters are formatted in given step/scenario method with the usage of attributes deriving from **ParameterFormatterAttribute**.

The **FormatAttribute** allows to specify format string, as presented below:
```c#
void Then_the_invoice_should_contain_product_with_price_of_AMOUNT(
     string product, [Format("{0:£0.00#}")]decimal amount)
{
   /* ... */
}
```
The example output of this step would be:
```
Step 6/7: THEN the invoice should contain product "wooden desk" with price of "£62.00"
```
If given format is applicable in multiple steps, it is possible to create own attribute deriving from it, like:
```c#
class GbpAttribute : FormatAttribute
{
    public GbpAttribute() : base("{0:£0.00#}") { }
}
/* ... */
void Then_the_invoice_should_contain_product_with_price_of_AMOUNT(
     string product, [Gbp]decimal amount)
{
}
```

The **ParameterFormatterAttribute** class itself is abstract and allows to create more advanced formatters by:
* overriding it's `FormatValue`() method,
* (optionally) overriding it's `CanFormat`() method to specify what parameter types are formattable by this class (by default all types will be accepted).

To see a sample implementation of this attribute, please take a look at [FormatBooleanAttribute](https://github.com/LightBDD/LightBDD/blob/2.x/src/LightBDD.Framework/Formatting/FormatBooleanAttribute.cs) or [FormatCollectionAttribute](https://github.com/LightBDD/LightBDD/blob/2.x/src/LightBDD.Framework/Formatting/FormatCollectionAttribute.cs).

The LightBDD.Framework package offers following predefined formatters:

* **FormatAttribute**<br>
  Represents parameter value with custom `string.Format()` format.<br>
  Applicable to: any type (by default), unless `SupportedType` property is set to something else.<br>
  Usage: `void Given_price_is_AMOUNT([Format("{0:£0.00#}")] decimal amount)`

* **FormatBooleanAttribute**<br>
  Represents boolean parameter with specified text corresponding to its value.<br>
  Applicable to: `boolean`.<br>
  Usage: `void Given_switch_is_STATE([FormatBoolean("on", "off")] bool state)`

* **FormatCollectionAttribute**<br>
  Represents parameter implementing `IEnumerable` interface with comma separated values. Allows to customize separator and value formatter.<br>
  Applicable to: any type implementing `IEnumerable` interface except `string`.<br>
  Usage: `void Given_colors_are_available([FormatCollection] string[] colors)`

Finally, it is possible to apply multiple attributes on given parameter, which may be useful if parameter is a collection.
Consider following code:
```c#
void Given_collection_with_values(
    [FormatCollection(valueFormat: "[{0}]")]
    [FormatBoolean("yes", "no")]
    [Format("{0:£0.00#}", SupportedType = typeof(decimal))]
    params object[] values)
{

}

/* ... */

Runner.RunScenario(
    _ => Given_collection_with_values(true, 3.15d, "text"),
    /* ... */
);
_ => Given_collection_with_values(true, 3.15d, "text")
```

It would render following output:
```
STEP 1/3: GIVEN collection with values "[yes], [£3.15], [text]"
```

_Note: Please note that before version 2.3.0 it was not possible to specify multiple formatting attributes on one method parameter._

### Formatting with (pre)configured formatters
Available since version 2.3.0.

While **ParameterFormatterAttribute** family offers lot of flexibility, it is only possible to use those attributes on specific scenario/step methods.
In case where given parameter type should be formatted in particular way in all scenario/step methods, it is possible to register formatter during [LightBDD configuration](LightBDD-Configuration-(v2.x)).

The `configuration.ValueFormattingConfiguration()` offers two methods to register formatters:
* `RegisterExplicit()` is used to register formatter for specific, closed type, such as `string` or `DateTime`, where formatter has to implement `IValueFormatter` interface,
* `RegisterGeneral()` is used to register formatter for any type that would fulfill the criteria specified in `CanFormat()` method of the formatter, where formatter has to implement `IConditionalValueFormatter` interface.

Sample registration:
```c#
[assembly: ConfiguredLightBddScope]
/* ... */

internal class ConfiguredLightBddScopeAttribute : LightBddScopeAttribute
{
    protected override void OnConfigure(LightBddConfiguration configuration)
    {
        configuration
            .ValueFormattingConfiguration()
            // default formatting for all dates
            .RegisterExplicit(typeof(DateTime), new DateTimeValueFormatter());
    }
}

internal class DateTimeValueFormatter : IValueFormatter
{
    public string FormatValue(object value, IValueFormattingService formattingService)
    {
        var date = (DateTime)value;
        return date.ToString("yyyy-MM-dd HH:mm");
    }
}
```

Formatter registered in that way will be used to format all `DateTime` instances passed directly or as a collection items, unless formatter is overridden with format attributes.

Sample usage code:
```c#
public class My_feature : FeatureFixture
{
    [Scenario]
    public void My_scenario()
    {
        Runner.RunScenario(
            _ => Given_there_are_invoices_for_dates(
                new DateTime(2015, 01, 01), 
                new DateTime(2015, 02, 01), 
                new DateTime(2015, 03, 02)),
            _ => When_I_request_invoices_before_date(new DateTime(2015, 03, 01)),
            _ => Then_I_should_get_invoices_with_dates(
                new DateTime(2015, 01, 01), 
                new DateTime(2015, 02, 01)));
    }

    // default collection formatting and default date formatting
    private void Given_there_are_invoices_for_dates(params DateTime[] dates)
    {
    }

    // default date formatting
    private void When_I_request_invoices_before_date(DateTime date)
    {
    }

    // custom formatting for dates, while preserving default collection formatting
    private void Then_I_should_get_invoices_with_dates([Format("date={0:yyyy/MM/dd}", SupportedType = typeof(DateTime))] params DateTime[] dates)
    {
    }
}
```

Example outcome:
```
SCENARIO: My scenario
  STEP 1/3: GIVEN there are invoices for dates "2015-01-01 00:00, 2015-02-01 00:00, 2015-03-02 00:00"...
  STEP 1/3: GIVEN there are invoices for dates "2015-01-01 00:00, 2015-02-01 00:00, 2015-03-02 00:00" (Passed after 9ms)
  STEP 2/3: WHEN I request invoices before date "2015-03-01 00:00"...
  STEP 2/3: WHEN I request invoices before date "2015-03-01 00:00" (Passed after <1ms)
  STEP 3/3: THEN I should get invoices with dates "date=2015/01/01, date=2015/02/01"...
  STEP 3/3: THEN I should get invoices with dates "date=2015/01/01, date=2015/02/01" (Passed after <1ms)
  SCENARIO RESULT: Passed after 54ms
```

_Continue reading: [Advanced Step Parameters](Advanced-Step-Parameters-(v2.x))_