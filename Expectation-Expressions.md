* [Introduction](#introduction)
* [Expect.To](#expectto)
* [List of expectations](#list-of-expectations)
  * [Basic expectations](#basic-expectations)
    * [Equal](#equal)
    * [BeIn](#bein)
    * [BeNull](#benull)
  * [Logical expectations](#logical-expectations)
    * [Not](#not)
    * [And](#and)
    * [Or](#or)
    * [BeAllTrue](#bealltrue)
    * [BeAnyTrue](#beanytrue)
  * [String expectations](#string-expectations)
    * [Match](#match)
    * [MatchIgnoreCase](#matchignorecase)
    * [BeLike](#belike)
    * [BeLikeIgnoreCase](#belikeignorecase)
  * [Collection expectations](#collection-expectations)
    * [Contain](#contain)
    * [EqualCollection](#equalcollection)
    * [EquivalentCollection](#equivalentcollection)
    * [AnyItem](#anyitem)
    * [EveryItem](#everyitem)
    * [BeEmpty](#beempty)
  * [Comparable type expectations](#comparable-type-expectations)
    * [BeBetween](#bebetween)
    * [BeGreaterThan](#begreaterthan)
    * [BeGreaterOrEqual](#begreaterorequal)
    * [BeLessThan](#belessthan)
    * [BeLessOrEqual](#belessorequal)
  * [Helper operations](#helper-operations)
    * [CastFrom](#castfrom)
    * [ToVerifiable](#toverifiable)
* [Custom expectations](#custom-expectations)

## Introduction

As LightBDD 2.4.0 has introduced [advanced step parameter types](Advanced-Step-Parameters) for specifying verifiable parameters for step methods, a set of expectation expressions has been introduced as well allowing to define more complex expectations for those parameters.

## Expect.To

The `Expect` class (from `LightBDD.Framework.Expectations` namespace) should be used to create expectations, like:
```c#
Expectation<string> expectation1 = Expect.To.Equal("text");
Expectation<string> expectation2 = Expect.To.BeLikeIgnoreCase("file*.txt");
Expectation<double> expectation3 = Expect.To.BeBetween(3.0, 4.0).And(x => x.Not.Equal(3.5));
```

The `Expectation<T>` instance is immutable (can be reused or cached) and offers following methods:
* `ExpectationResult Verify(T value, IValueFormattingService formattingService)` - function allowing to verify given `value` returning the result specifying if expectation has been met and message if it did not. The `formattingService` is used to format the verification message. Example:
  ```c#
  var result = expectation1.Verify("TEXT", ValueFormattingServices.Current);
  // result.IsValid: false
  // result.Message: expected: equals 'text', but got: 'TEXT'
  ```
  ```c#
  var result = expectation3.Verify(8, ValueFormattingServices.Current);
  // result.IsValid: false
  // result.Message: expected: (between '3' and '4' and not equals '3.5'), but got: '8'
  //     expected: between '3' and '4', but got: '8'
  ```
  _... this example shows that failing parts of expression are decomposed to help pinning down the reason._
* `string Format(IValueFormattingService formattingService)` to format the expression itself:
  ```c#
  var text = expectation2.Format(ValueFormattingServices.Current);
  // like 'file*.txt' ignore case
  ```
* `string ToString()` to format expression using default `ValueFormattingServices.Current` instance.

## List of expectations

Below, a list of supported expectation expressions is presented.

### Basic expectations
#### Equal

Signature:
```c#
Expectation<T> Equal<T>(T expected)
```

Expects values to equal specified expected value, where `object.Equals(x, y)` is used to verify it.

Usages: 
```c#
Expect.To.Equal("John");
Expect.To.Equal(3.14);
```

#### BeIn

Signature:
```c#
Expectation<T> BeIn<T>(params T[] expectedCollection)
```

Expects values to equal one of values in specified collection, where `expectedCollection.Contains(value)` is used to verify it.

Usages: 
```c#
Expect.To.BeIn("banana", "orange", "pear");
```

#### BeNull
### Logical expectations
#### Not
#### And
#### Or
#### BeAllTrue
#### BeAnyTrue
### String expectations
#### Match
#### MatchIgnoreCase
#### BeLike
#### BeLikeIgnoreCase
### Collection expectations
#### Contain
#### EqualCollection
#### EquivalentCollection
#### AnyItem
#### EveryItem
#### BeEmpty
### Comparable type expectations
#### BeBetween
#### BeGreaterThan
#### BeGreaterOrEqual
#### BeLessThan
#### BeLessOrEqual
### Helper operations
#### CastFrom
#### ToVerifiable
## Custom expectations

_Continue reading: [Test Progress Notification](Test-Progress-Notification)_