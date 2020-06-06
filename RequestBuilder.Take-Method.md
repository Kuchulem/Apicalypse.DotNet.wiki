Sets the maximum number of elements to be returned by the query.

> **Note :** Each call to a `Take` method initialises from scratch the statement.

## Overloads

| Method | Description |
| -- | -- |
| [Take(int)](#takeint) | Sets the maximum number of elements to be returned by the query. |

## Take(int)

Sets the maximum number of elements to be returned by the query.

### Parameters

`count` [int](https://docs.microsoft.com/fr-fr/dotnet/api/system.int32?view=netstandard-2.1)

The maximum number of elements to return.

### Returns

[RequestBuilder&lt;T&gt;](RequestBuilder-Class)

the instance of the request builder. Allowing to chain the methods.

### Example

Get a maximum on 20 elements : 

```csharp
var builder = new RequestBuilder<ApiModel.Person>();

builder.Take(20);
```

results in `limit 20;`