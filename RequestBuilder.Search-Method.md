Sets the search statement of the query.

> **Note :** Each call to a `Search` method initialises from scratch the statement.

## Overloads

| Method | Description |
| -- | -- |
| [Search(string)](#searchstring) | Sets the search statement of the query. |

## Search(string)

Sets the search statement of the query.

### Parameters

`search` [string](https://docs.microsoft.com/fr-fr/dotnet/api/system.string?view=netstandard-2.1)

The string to search in the API endpoint.

### Returns

[RequestBuilder&lt;T&gt;](RequestBuilder-Class)

the instance of the request builder. Allowing to chain the methods.

### Example

Search for `"Foo"` in the API endpoint : 

```csharp
var builder = new RequestBuilder<ApiModel.Person>();

builder.Search("Foo");
```

results in `search "Foo";`