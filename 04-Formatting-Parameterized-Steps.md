Page version: **2.x** / [1.x](04-Formatting-Parameterized-Steps-(v1.x))

### Formatting rules for parameterized steps

Parameterized steps can be used only with extended scenario definition syntax, like:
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

The step name is formed from step type, step method name and values of passed parameters, where:
* step type is capitalized and put at the beginning,
* step method name is formatted according to standard rules (see [2. Tests Structure and Conventions](02-Tests-structure-and-conventions))
* parameter values are converted to string and inserted in quotes into text, according to rules described below.

Rules for placing parameter values in step name bases on parameter name and are as follows (first matching rule would be used):
* it will replace first occurrence of variable name written in capital letters (```void Price_is_AMOUNT_dollars(int amount)``` => ```Price is "27" dollars```)
* it will placed after first occurrence of variable name (```void Product_is_in_stock(string product)``` => ```Product "desk" is in stock```)
* it will placed at the end of step name (```void Product_is_in_stock(string productId)``` => ```Product is in stock [productId: "ABC123"]```)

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

### Formatting step parameter values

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

|Formatter|Usage|Description|
|---------|-----|-----------|
|FormatAttribute|`void Given_price_is_AMOUNT([Format("{0:£0.00#}")]decimal amount)`|Represents parameter value with custom `string.Format()` format.|
|FormatBooleanAttribute|`void Given_switch_is_STATE([FormatBoolean("on","off")]bool state)`|Represents boolean parameter with specified text corresponding to its value.|
|FormatCollectionAttribute|`void Given_colors_are_available([FormatCollection]string[] colors)`|Represents parameter implementing `IEnumerable` interface with comma separated values. Allows to customize separator and value formatter.|

_Continue reading: [5. Test Progress Notification](05-Test-Progress-Notification)_