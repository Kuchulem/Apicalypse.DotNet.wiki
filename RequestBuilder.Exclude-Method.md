Sets the list of fields to be excluded from an Apicalypse query language based API.

> **Note :** This method will throw an exception if called after the [Select](RequestBuilder.Select-Method) method, as they are not compatible.

## Overloads

| Method | Description |
| -- | -- |
| [Exclude(Expression&lt;Func&lt;T, object&gt;&gt;)](#excludeexpressionfunct-object-predicate) | Sets the fields to exclude from the query response. Correspond to the `exclude` statement |

## Exclude(Expression&lt;Func&lt;T, object&gt;&gt; predicate)

Sets the fields to exclude from the query response.

The `T` generic comes from the instanciation of the `RequestBuilder<T>` class.

### Parameters

`predicate` [Expression](https://docs.microsoft.com/fr-fr/dotnet/api/system.linq.expressions.expression-1?view=netstandard-2.1)&lt;[Func](https://docs.microsoft.com/fr-fr/dotnet/api/system.func-1?view=netstandard-2.1)<[T](RequestBuilder-Class#type-parameters), [object](https://docs.microsoft.com/fr-fr/dotnet/api/system.object?view=netstandard-2.1)>> 

A predicate returning either a property or a list of properties from the `T` generic.

### Returns

[RequestBuilder&lt;T&gt;](RequestBuilder-Class)

the instance of the request builder. Allowing to chain the methods.

### Example

Set a single field from the `T` generic class to the fields to be excluded.

```csharp
var builder = new RequestBuilder<ApiModel.Person>();

builder.Exclude(person => person.FirstName);
```

results in `exclude first_name;`

Set a list of fields to be excluded by returning a new object :

```csharp
var builder = new RequestBuilder<ApiModel.Person>();

builder.Exclude(person => new {
    person.FirstName,
    person.LastName,
    person.Age
});
```

Results in `exclude first_name,last_name,age;` 
