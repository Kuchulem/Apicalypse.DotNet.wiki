Sets the list of fields to be selected from an Apicalypse query language based API.

> **Note :** Each call to a `Select` method initialises from scratch the fields to be selected.

## Overloads

| Method | Description |
| -- | -- |
| [Select(Expression&lt;Func&lt;T, object&gt;&gt;)](#selectexpressionfunct-object-predicate) |Sets the fields for the query from a predicate listing the properties to display. |
| [Select&lt;TSelected&gt;](#selecttselect) | Uses the `TSelect` type class as the list of fields to be selected in the query. |

## Select(Expression&lt;Func&lt;T, object&gt;&gt; predicate)

Sets the fields for the query from a predicate listing the properties to display.

The `T` generic comes from the instanciation of the `RequestBuilder<T>` class.

### Parameters

`predicate` [Expression](https://docs.microsoft.com/fr-fr/dotnet/api/system.linq.expressions.expression-1?view=netstandard-2.1)&lt;[Func](https://docs.microsoft.com/fr-fr/dotnet/api/system.func-1?view=netstandard-2.1)<[T](RequestBuilder-Class#type-parameters), [object](https://docs.microsoft.com/fr-fr/dotnet/api/system.object?view=netstandard-2.1)&gt;&gt;

A predicate returning either a property or a list of properties from the `T` generic.

### Returns

[RequestBuilder&lt;T&gt;](RequestBuilder-Class)

the instance of the request builder. Allowing to chain the methods.

### Example

Set a single field from the `T` generic class to the fields to select.

```csharp
var builder = new RequestBuilder<ApiModel.Person>();

builder.Select(person => person.FirstName);
```

results in `fields first_name;`

Set a list of fields to be select by returning a new object :

```csharp
var builder = new RequestBuilder<ApiModel.Person>();

builder.Select(person => new {
    person.FirstName,
    person.LastName,
    person.Age
});
```

Results in `fields first_name,last_name,age;` 

## Select&lt;TSelect&gt;()

Uses the `TSelect` type class as the list of fields to be selected in the query.

### Type Parameters

`TSelect`
The type class from witch to gather the properties that will be converted to selected fields in the query.

> You can use the [Include](IncludeAttribute-Class) attribute on the properties of the class to include propoerties from linked entities.
>
>The [Exclude](ExcludeAttribute-Class) attribute will allow you to not include the properties that bears it.


### Returns

[[RequestBuilder&lt;T&gt;|RequestBuilder-Class]]

the instance of the request builder. Allowing to chain the methods.

### Example

The `ClientModel.Person` type reproesents the class defined in the application model :

```csharp
namespace ClientModel
{
    class Person
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public int Age { get; set; }
    }
}
```

Call the `Select<TSelect>()` method :

```csharp
var builder = new RequestBuilder<ApiModel.Person>();

builder.Select<ClientModel.Person>();
```

Results in `fields first_name,last_name,age;`

To provide 