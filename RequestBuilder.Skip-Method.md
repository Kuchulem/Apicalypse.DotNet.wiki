Sets the index to start returning result to the query.

> **Note :** Each call to a `Skip` method initialises from scratch the statement.

## Overloads

| Method | Description |
| -- | -- |
| [Skip(int)](#skipint) | Sets the index to start returning result to the query. |

## Skip(int)

Sets the index to start returning result to the query.

### Parameters

`count` [int](https://docs.microsoft.com/fr-fr/dotnet/api/system.int32?view=netstandard-2.1)

The index where to start.

### Returns

[RequestBuilder&lt;T&gt;](RequestBuilder-Class)

the instance of the request builder. Allowing to chain the methods.

### Example

Start after 20th element : 

```csharp
var builder = new RequestBuilder<ApiModel.Person>();

builder.Skip(20);
```

results in `offset 20;`