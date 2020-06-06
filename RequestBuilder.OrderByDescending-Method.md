Adds an descending order by statement to the query.

> **Note :** To add multiple orders you can return an object instead of a single property but to combine with [OrderBy](RequestBuilder.OrderBy-Method) you may have to call both methods multiple time.
> 
> The calls orders defines the sorts orders in the statement. 

## Overloads

| Method | Description |
| -- | -- |
| [OrderByDescending(Expression&lt;Func&lt;T, object&gt;&gt;)](#orderbydescendingexpressionfunct-object-predicate) | Adds  fields to sort in descending order to the query. Correspond to the `sort` statement with the `desc` modifier. |

## OrderByDescending(Expression&lt;Func&lt;T, object&gt;&gt; predicate)

Adds fields to sort in descending order to the query.

The `T` generic comes from the instanciation of the `RequestBuilder<T>` class.

### Parameters

`predicate` [Expression](https://docs.microsoft.com/fr-fr/dotnet/api/system.linq.expressions.expression-1?view=netstandard-2.1)&lt;[Func](https://docs.microsoft.com/fr-fr/dotnet/api/system.func-1?view=netstandard-2.1)<[T](RequestBuilder-Class#type-parameters), [object](https://docs.microsoft.com/fr-fr/dotnet/api/system.object?view=netstandard-2.1)>> 

A predicate returning either a property or a list of properties from the `T` generic.

### Returns

[RequestBuilder&lt;T&gt;](RequestBuilder-Class)

the instance of the request builder. Allowing to chain the methods.

### Example

Set a single field from the `T` generic class to the fields to be sorted.

```csharp
var builder = new RequestBuilder<ApiModel.Person>();

builder.OrderByDescending(person => person.FirstName);
```

results in `sort first_name desc;`

Set a list of fields to be sorted by returning a new object :

```csharp
var builder = new RequestBuilder<ApiModel.Person>();

builder.OrderByDescending(person => new {
    person.FirstName,
    person.LastName
});
```

Results in `sort first_name desc,last_name desc;` 

Set a list of fields to sort by combining with [OrderBy](RequestBuilder.OrderBy-Method) :

```csharp
var builder = new RequestBuilder<ApiModel.Person>();

builder
    .OrderBy(person => person.FirstName)
    .OrderByDescending(person => person.Age)
    .OrderBy(person => person.LastName);
```

Results in `sort first_name,age desc,last_name;` 
