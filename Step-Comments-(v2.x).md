Page version: [3.x](Step-Comments) / **2.x** / [1.x](Step-Comments-(v1.x))

It is possible to comment currently executed step by using **StepExecution.Current.Comment()** method.
The usage of mentioned method is valid only in a scope of test step, otherwise an exception will be thrown.

```c#
private void Given_product_is_in_stock()
{
	var product = "product";
	_stock.Add(product);
	StepExecution.Current.Comment($"Added '{product}' to the stock");
}

private void When_customer_adds_it_to_the_basket()
{
	var product = "product";
	StepExecution.Current.Comment($"Transferring '{product}' to the basket");
	_transferResult = _stock.TransferToBasket(_basket, product);
}
```

It is possible to comment given step multiple times, however if empty or null comments will be ignored.

All comments would be recorded by **DefaultProgressNotifier**:
```
SCENARIO: [Ticket-7] Successful addition
  STEP 1/5: GIVEN product is in stock...
  STEP 1/5: // Added 'product' to the stock //
  STEP 1/5: GIVEN product is in stock (Passed after 2ms)
  STEP 2/5: WHEN customer adds it to the basket...
  STEP 2/5: // Transferring 'product' to the basket //
  STEP 2/5: WHEN customer adds it to the basket (Passed after 123ms)
  STEP 3/5: THEN the product addition should be successful...
  STEP 3/5: THEN the product addition should be successful (Passed after 4ms)
  STEP 4/5: AND the basket should contain the product...
  STEP 4/5: AND the basket should contain the product (Passed after 1ms)
  STEP 5/5: AND the product should be removed from stock...
  STEP 5/5: AND the product should be removed from stock (Ignored after 1ms)
  SCENARIO RESULT: Ignored after 155ms
    Step 5: Product removal from stock is not implemented yet
```

All comments would be also included in the reports ([see example reports](https://github.com/LightBDD/LightBDD/wiki/Generating-Reports-(v2.x)#supported-report-formatters)).

_Continue reading: [Extending test behavior](Extending-test-behavior-(v2.x))_