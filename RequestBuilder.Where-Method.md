Defines the filters to apply to the query. Correspond to the `where` statement.

> **Note :** Each call to the `Where` method initialises from scratch the filters.

## Overloads

| Method | Description |
| -- | -- |
| [Where(Expression&lt;Func&lt;T, bool&gt;&gt;)](#whereexpressionfunct-bool-predicate) | Defines the filters to apply to the query. |

## Where(Expression&lt;Func&lt;T, bool&gt;&gt; predicate)

Defines the filters to apply to the query.

The `T` generic comes from the instanciation of the `RequestBuilder<T>` class.

### Parameters

`predicate` [Expression](https://docs.microsoft.com/fr-fr/dotnet/api/system.linq.expressions.expression-1?view=netstandard-2.1)&lt;[Func](https://docs.microsoft.com/fr-fr/dotnet/api/system.func-1?view=netstandard-2.1)<[T](RequestBuilder-Class#type-parameters), [bool](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=netstandard-2.1)>>

A predicate that returns the result of a test based on the `T` type class properties.

The detailed list of comparison operations is available [here](#comparison-operations)

### Returns

[RequestBuilder&lt;T&gt;](RequestBuilder-Class)

the instance of the request builder. Allowing to chain the methods.

### Comparison Operations

Here is a list of operations supported by the `Where` method in the predicate.

#### Relational operators

The predicate supports all the relational operators used for comparison : `==`, `!=`, `>`, `<=`, ...

#### Conditional operators

The conditional operators `&&` and `||` are both supported. Allowing to combine multiple comparisons.

#### String comparison

The [Apicalypse](https://apicalypse.io/syntax/) website provides few information about string comparison capabilities. At least other that the `=` and `!=` operators.

Based on the Apicalypse implementations of [IGDB](https://api-docs.igdb.com/#available-postfixes) for postfixes, we provided some more advanced string comparison machanics.

The following string methods can be used with their related postfixes :

| Method | postfix example |
| -- | -- |
| [Contains](https://docs.microsoft.com/en-us/dotnet/api/system.string.contains?view=netstandard-2.1)([string](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=netstandard-2.1), [ComparisonType](https://docs.microsoft.com/en-us/dotnet/api/system.stringcomparison?view=netstandard-2.1)) | `= *"Foo"*` or `~ *"Foo"*` (if ComparisonType has IgnoreCase flag) |
| [StartsWith](https://docs.microsoft.com/en-us/dotnet/api/system.string.startswith?view=netstandard-2.1)([string](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=netstandard-2.1), [ComparisonType](https://docs.microsoft.com/en-us/dotnet/api/system.stringcomparison?view=netstandard-2.1)) | `= "Foo"*` or `~ "Foo"*` (if ComparisonType has IgnoreCase flag) |
| [EndsWith](https://docs.microsoft.com/en-us/dotnet/api/system.string.endswith?view=netstandard-2.1#System_String_Contains_System_String_System_StringComparison_)([string](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=netstandard-2.1),[ComparisonType](https://docs.microsoft.com/en-us/dotnet/api/system.stringcomparison?view=netstandard-2.1)) | `= *"Foo"` or `~ *"Foo"` (if ComparisonType has IgnoreCase flag) |

> **Note :** The `ComparisonType` parameter is always optional and only used for its IgnoreCase flag. The culture based flags will be ignored.

#### Array comparison

[Apicalypse](https://apicalypse.io/syntax/#where) provides som interesting ways to manage arrays. Here are their counterparts with the library :

> **Note :** the array comparison only work between a member of the `T` generic class and an array newly instanciated in the predicate. Using a variable will result in unwanted behaviours.
>
> The comparison methods **must** be called from the new array, not the `T` member.
> 
> ie : `new [] {39, 40, 41}.Contains(person.Age)`

| Method | postfix example |
| -- | -- |
| [Contains](https://docs.microsoft.com/fr-fr/dotnet/api/system.linq.enumerable.contains?view=netcore-3.1)([object](https://docs.microsoft.com/fr-fr/dotnet/api/system.object?view=netstandard-2.1)) | `= (39,40,41)` |
| [Equals](https://docs.microsoft.com/fr-fr/dotnet/api/system.object.equals?view=netstandard-2.1)([IEnumerable&lt;T&gt;](https://docs.microsoft.com/fr-fr/dotnet/api/system.collections.generic.ienumerable-1?view=netstandard-2.1)) | `= {39,40,41}` |
| [IsContainedIn](IEnumerableExtensions.IsContainedIn-Method)([IEnumerable&lt;T&gt;](https://docs.microsoft.com/fr-fr/dotnet/api/system.collections.generic.ienumerable-1?view=netstandard-2.1)) | `= [39,40,41]` |

#### Unary operator

The unary operator `!` can be used to invert an expression, for string and array comparisons. The behaviour will change from one to the other.

ie : 

`!person.LastName.Contains("Doe")` will result in `last_name != *"Doe"*`.

`!(new [] { 39, 40, 41 }.Contains(person.Age))`will result in `person.Age = ![39,40,41]`

### Example

Sets a simple comparison operation :

```csharp
var builder = new RequestBuilder<ApiModel.Person>();

builder.Where(person => person.Age > 20 && person.Age <= 30);
```

results in `where age > 20 & age <= 30;`

With string and array operations

```csharp
var builder = new RequestBuilder<ApiModel.Person>();

builder.Where(person => 
    new [] { 20, 21, 22 }.Contains(person.Age)
    && person.LastName.StartsWith("d", StringComparison.InvariantCultureIgnoreCase)
    && new [] { "dragon", "qwerty", "123123" }.Contains(person.PreviousPasswords) // don't blame me for clear passwords and passwords history, this is for example only.
});
```

Results in `where age = (20,21,22) & last_name ~ "d"* & previous_passwords = ["dragon","qwerty","123123"];`.