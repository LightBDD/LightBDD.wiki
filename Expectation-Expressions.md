Page version: **3.x** / [2.x](Expectation-Expressions-(v2.x))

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
  * [Type expectations](#type-expectations)
    * [BeOfType](#beoftype)
    * [BeCastableTo](#becastableto)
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
Since version 3.6.0 the expectation supports comparison between different types of numeric values, i.e. `sbyte, byte, ushort, short, int, uint, long, ulong, float, double, decimal` and returns `true` if both values are conversible to the same type without precision loss, nor overflow and both values are equal.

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

Signature:
```c#
Expectation<object> BeNull()
Expectation<T> BeNull<T>() where T : class
```

Expects values to be null.

Usages: 
```c#
Expect.To.BeNull();
Expect.To.BeNull<string>();
```

### Logical expectations
#### Not

Signature:
```c#
IExpectationComposer Not {get; }
```

Negates the following expectation.

Usages: 
```c#
Expect.To.Not.BeNull();
Expect.To.Not.Equal(4);
```

Notes:
* only the first following expectation is negated. If the expectation is extended with methods such as [And](#and) / [Or](#or), they have to be negated independently, i.e. `Expect.To.Not.BeNull().And(x => x.Not.Equal("abc"))`
* applying `Not` twice will restore the original expectation, i.e. `Expect.To.Not.Not.BeNull()` is equivalent to `Expect.To.BeNull()`.

#### And

Signature:
```c#
Expectation<T> And<T>(this IExpectation<T> expectation, Func<IExpectationComposer, IExpectation<T>> andExpectation)
```

Extends the specified `expectation` with `andExpectation`, where both have to be fulfilled.

Usages: 
```c#
Expect.To.BeBetween(0, 10).And(x => x.Not.Equal(3));
Expect.To.Not.BeNull<string>().And(x => x.Not.BeEmpty());
```

Notes:
* the `Not` modifier negates only the directly following expectation, so have to be applied on left and right expectation separately.

#### Or

Signature:
```c#
Expectation<T> Or<T>(this IExpectation<T> expectation, Func<IExpectationComposer, IExpectation<T>> orExpectation)
```

Extends the specified `expectation` with `orExpectation`, where one or both have to be fulfilled.

Usages: 
```c#
Expect.To.BeNull<string>().Or(x => x.BeEmpty());
Expect.To.BeLessThan(3).Or(x => x.BeGreaterThan(5))
```

Notes:
* the `Not` modifier negates only the directly following expectation, so have to be applied on left and right expectation separately.

#### BeAllTrue

Signature:
```c#
Expectation<T> BeAllTrue<T>(params Func<IExpectationComposer, IExpectation<T>>[] expectationBuilder)
```

Expect values to fulfill all the expectations specified by `expectationBuilder` collection.

Usages: 
```c#
Expect.To.BeAllTrue(x => x.BeGreaterThan(3), x => x.BeLessThan(8), x => x.Not.Equal(5));
Expect.To.Not.BeAllTrue(x => x.BeNull(), x => x.BeEmpty<string>());
```

Notes:
* the `Not` modifier used before `BeAllTrue()` is applied on all specified expectations,
* the `Expect.To.BeAllTrue<T>()` with no sub-expectations always returns success.

#### BeAnyTrue

Signature:
```c#
Expectation<T> BeAnyTrue<T>(params Func<IExpectationComposer, IExpectation<T>>[] expectationBuilder)
```

Expect values to fulfill any of the expectations specified by `expectationBuilder` collection.

Usages: 
```c#
Expect.To.BeAnyTrue(x => x.BeGreaterThan(8), x => x.BeLessThan(3), x => x.Not.Equal(5));
Expect.To.Not.BeAnyTrue(x => x.BeLessThan(3), x => x.BeGreaterThan(5));
```

Notes:
* the `Not` modifier used before `BeAnyTrue()` is applied on all specified expectations,
* the `Expect.To.BeAnyTrue<T>()` with no sub-expectations always returns failure (actually it does not due to bug [#148](https://github.com/LightBDD/LightBDD/issues/148)).

### String expectations
#### Match

Signature:
```c#
Expectation<string> Match(string pattern)
Expectation<string> Match(string pattern, RegexOptions options)
```

Expect values to match regular expression specified by parameter `pattern`, using full, case-sensitive matching.  
With LightBDD 3.9.0 an overload was added with `options` parameter.

Usages: 
```c#
Expect.To.Match("fi.e[0-9]+.txt");
```

Notes:
* the whole string has to match the specified pattern, i.e. `$"^{pattern}$"` regex is used under the hood.
* the overload without `RegexOptions options` parameter uses `RegexOptions.None` for the underlying regex. Inline control characters can be used to alter these options ([see Microsoft documentation](https://learn.microsoft.com/en-us/dotnet/standard/base-types/regular-expression-options)).

#### MatchIgnoreCase

Signature:
```c#
Expectation<string> MatchIgnoreCase(string pattern)
```

Expect values to match regular expression specified by parameter `pattern`, using full, case insensitive matching.

Usages: 
```c#
Expect.To.MatchIgnoreCase("fi.e[0-9]+.txt");
```

Notes:
* the whole string has to match the specified pattern, i.e. `$"^{pattern}$"` regex is used under the hood.

#### BeLike

Signature:
```c#
Expectation<string> BeLike(string pattern)
```

Expect values to match specified `pattern`, using full, case sensitive matching, where `pattern` can contain following wildcards:
* `?` - any character,
* `#` - any digit,
* `*` - 0 or more characters.

Usages: 
```c#
Expect.To.BeLike("report###-*.txt");
```

Notes:
* the whole string has to match the specified pattern. Use `*` wildcard to match part of the string, i.e. `text*`.

#### BeLikeIgnoreCase

Signature:
```c#
Expectation<string> BeLikeIgnoreCase(string pattern)
```

Expect values to match specified `pattern`, using full, case insensitive matching, where `pattern` can contain the following wildcards:
* `?` - any character,
* `#` - any digit,
* `*` - 0 or more characters.

Usages: 
```c#
Expect.To.BeLikeIgnoreCase("report###-*.txt");
```

Notes:
* the whole string has to match the specified pattern. Use `*` wildcard to match part of the string, i.e. `text*`.

### Type expectations
#### BeOfType

Signature:
```c#
Expectation<object> BeOfType<T>()
```

Expect values to be of type `T` where the actual type has to be the same as expected.

Usages: 
```c#
Expect.To.BeOfType<string>();
```

#### BeCastableTo

Signature:
```c#
Expectation<object> BeCastableTo<T>()
```

Expect values to be castable to type `T`, which means that:
- they are of type `T` or derive from this type,
- they implement it, if `T` is an interface,
- they are convertible to `T` if both, expected and actual values are numeric types and conversion is not lossless,
- they are convertible via boxing/unboxing operation, including `Nullable<>` type,
- the actual value is `null` while `T` is the reference type.

Usages: 
```c#
Expect.To.BeCastableTo<IEnumerable>();
```

### Collection expectations
#### Contain

Signature:
```c#
Expectation<IEnumerable<T>> Contain<T>(T value)
```

Expect collections to contain the `value`, where comparison is done using the standard `IEnumerable<T>.Contains()` method.

Usages: 
```c#
Expect.To.Contain("banana");
```

#### EqualCollection

Signature:
```c#
Expectation<IEnumerable<T>> EqualCollection<T>(IEnumerable<T> collection)
Expectation<IEnumerable<T>> EqualCollection<T>(params T[] collection)
```

Expect collections to equal the specified `collection`, where:
* both collections have to be of the same size
* items are compared in the same order, using `object.Equals()` method.

Usages: 
```c#
Expect.To.EqualCollection("banana", "apple");
Expect.To.EqualCollection(Enumerable.Range(0, 20));
```

#### EquivalentCollection

Signature:
```c#
Expectation<IEnumerable<T>> EquivalentCollection<T>(IEnumerable<T> collection)
Expectation<IEnumerable<T>> EquivalentCollection<T>(params T[] collection)
```

Expect collections to be equivalent to the specified `collection`, where:
* both collections have to be of the same size
* items are compared using `object.Equals()` method, but items does not have to be in the same order.

Usages: 
```c#
Expect.To.EquivalentCollection("banana", "apple");
Expect.To.EquivalentCollection(Enumerable.Range(0, 20));
```

#### AnyItem

Signature:
```c#
Expectation<IEnumerable<T>> AnyItem<T>(Func<IExpectationComposer, IExpectation<T>> expectationBuilder)
```

Expect collections contain at least one item fulfilling the expectation specified by `expectationBuilder`.

Usages: 
```c#
Expect.To.AnyItem(item => item.Contain('a'))
```

Notes:
* `Expect.To.AnyItem<T>()` always returns failure due to lack of successfully evaluated sub-expectations.

#### EveryItem

Signature:
```c#
Expectation<IEnumerable<T>> EveryItem<T>(Func<IExpectationComposer, IExpectation<T>> expectationBuilder)
```

Expect collections with all items fulfilling the expectation specified by `expectationBuilder`.

Usages: 
```c#
Expect.To.EveryItem(item => item.Contain('a'))
```

Notes:
* `Expect.To.EveryItem<T>()` always returns true as there is no negatively evaluated sub-expectations.

#### BeEmpty

Signature:
```c#
Expectation<IEnumerable> BeEmpty()
Expectation<T> BeEmpty<T>() where T : IEnumerable
```

Expect collections to be empty.

Usages: 
```c#
Expect.To.BeEmpty()
Expect.To.BeEmpty<string>()
Expect.To.BeEmpty<char[]>()
```

### Comparable type expectations
#### BeBetween

Signature:
```c#
Expectation<T> BeBetween<T>(T a, T b) where T : IComparable<T>
```

Expect values to be between value `a` and `b`, where parameter values are excluded from comparison.  
The expectation can be specified for any type implementing `IComparable<T>` interface.

Usages: 
```c#
Expect.To.BeBetween(2, 5);
Expect.To.BeBetween(5, 2);
```

Notes:
* there is no difference if parameter `a` value is lower or higher than parameter `b` value.

#### BeGreaterThan

Signature:
```c#
Expectation<T> BeGreaterThan<T>(T value) where T : IComparable<T>
```

Expect values to be greater than the specified value.  
The expectation can be specified for any type implementing `IComparable<T>` interface.

Usages: 
```c#
Expect.To.BeGreaterThan(2);
Expect.To.BeGreaterThan("abc");
Expect.To.BeGreaterThan(TimeSpan.FromSeconds(2));
```

#### BeGreaterOrEqual

Signature:
```c#
Expectation<T> BeGreaterOrEqual<T>(T value) where T : IComparable<T>
```

Expect values to be greater than or equal to the specified value.  
The expectation can be specified for any type implementing `IComparable<T>` interface.

Usages: 
```c#
Expect.To.BeGreaterOrEqual(2);
Expect.To.BeGreaterOrEqual("abc");
Expect.To.BeGreaterOrEqual(TimeSpan.FromSeconds(2));
```

#### BeLessThan

Signature:
```c#
Expectation<T> BeLessThan<T>(T value) where T : IComparable<T>
```

Expect values to be less than the specified value.  
The expectation can be specified for any type implementing `IComparable<T>` interface.

Usages: 
```c#
Expect.To.BeLessThan(2);
Expect.To.BeLessThan("abc");
Expect.To.BeLessThan(TimeSpan.FromSeconds(2));
```

#### BeLessOrEqual

Signature:
```c#
Expectation<T> BeLessOrEqual<T>(T value) where T : IComparable<T>
```

Expect values to be less than or equal to the specified value.  
The expectation can be specified for any type implementing `IComparable<T>` interface.

Usages: 
```c#
Expect.To.BeLessOrEqual(2);
Expect.To.BeLessOrEqual("abc");
Expect.To.BeLessOrEqual(TimeSpan.FromSeconds(2));
```

### Helper operations
#### CastFrom

Signature:
```c#
Expectation<TBase> CastFrom<TDerived, TBase>(this IExpectation<TDerived> expectation, TypeRef<TBase> baseTypeRef)
  where TDerived : TBase
```

Creates a base type expectation for given expectation, that internally will cast `TBase` to `TDerived` type during evaluation.

Usages: 
```c#
IExpectation<object> expectation = Expect.To.MatchRegex("[0-9]+").CastFrom(Expect.Type<object>());
```

Notes:
* the `CastFrom()` method is helpful in the scenarios where expectation has to be of base type but the type can be cast to derived one,
* if the type used in evaluation cannot be cast to `TDerived` the expectation will fail,
* there is no explicit method like `CastTo()` present, as all expectations for type `TBase` can be represented as expectations for type `TDerived`, i.e:
  ```c#
  IExpectation<object> baseExpectation = Expect.To.Not.BeNull();
  IExpectation<string> expectation = baseExpectation;
  ```
* Since version 3.6.0 the expectation supports conversion between different types of numeric values, i.e. `sbyte, byte, ushort, short, int, uint, long, ulong, float, double, decimal` as long as conversion can be performed without precision loss, nor overflow.

#### ToVerifiable

Signature:
```c#
Verifiable<T> ToVerifiable<T>(this IExpectation<T> expectation)
```

Creates the `Verifiable<T>` instance out of the specified expectation.

Usages: 
```c#
Expectation<IEnumerable<object>> expectation = Expect.To.Not.BeEmpty().And(x => x.EveryItem(item => item.Not.BeNull()));
Verifiable<IEnumerable<object>> verifiable1 = expectation.ToVerifiable();

// it is possible to precise the type parameter:
Verifiable<object[]> verifiable2 = expectation.ToVerifiable<object[]>();
Verifiable<List<string>> verifiable3 = expectation.ToVerifiable<List<string>>();
```

Notes:
* the `ToVerifiable()` method allows to precise the type `T` of `Verifiable<T>` which makes it useful in scenarios where expectation and verifiable type parameter are not the same.

## Custom expectations

Writing custom expectations is a very straight forward process as long as few basic rules are followed.

Let's assume that we want to create an expectation verifying that value is null or empty collection:
```c#
IExpectation<IEnumerable> expectation = Expect.To.BeNullOrEmpty();
```

The implementation of such expectation would be as follows:
```c#
public static Expectation<IEnumerable> BeNullOrEmpty(this IExpectationComposer composer)
{
    return composer.ComposeSimple<IEnumerable>(
        formatter => "null or empty",
        x => x == null || !x.Cast<object>().Any());
}
```

The `BeNullOrEmpty()` expectation:
* uses `this IExpectationComposer composer`, so that it is possible to use it with `Expect.To.` expression,
* returns the concrete `Expectation<>` type, so that it can be implicitly converted to `Verifiable<>` type if needed (if we return `IExpectation<>` type, such implicit conversion won't be possible, so it's recommended to always return concrete `Expectation<>` type),
* the type parameter of the returned `Expectation<>` is the most base type (`IEnumerable`) that still allows to write such expectation (so that the expectation could be used in the widest context),
* the `composer.ComposeSimple<>()` is used internally to implement the expectation, where:
  * the description is `"null or empty"` (it is used when expectation is rendered),
  * the predicate is `x == null || !x.Cast<object>().Any()`.

Example usage:
```c#
var expectation = Expect.To.BeNullOrEmpty();
var result = expectation.Verify(new []{1, 2, 3}, ValueFormattingServices.Current);
Console.WriteLine(result.Message);
```

Example outcome: `expected: null or empty, but got: '1, 2, 3'`

To make this expectation expression applicable in more contexts, it is worth to add an overload allowing to specify target type, i.e.:
```c#
public static Expectation<T> BeNullOrEmpty<T>(this IExpectationComposer composer) where T: IEnumerable
{
    return composer.ComposeSimple<T>(
        formatter => "null or empty",
        x => x == null || !x.Cast<object>().Any());
}
```
... that will allow to write expectation like: `Expect.To.BeNullOrEmpty<string>()`.

To see more examples, please feel free to browse [ExpectationExtensions.cs](https://github.com/LightBDD/LightBDD/blob/master/src/LightBDD.Framework/Expectations/ExpectationExtensions.cs).

_Continue reading: [Test Progress Notification](Test-Progress-Notification)_