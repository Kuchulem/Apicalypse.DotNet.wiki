Builds the query and provides a [ApicalypseRequest](ApicalypseRequest-Class) instance.

> **Note :** Each call returns a different instance.

## Overloads

| Method | Description |
| -- | -- |
| [Build()](#build) | Builds the query and provides a [ApicalypseRequest](ApicalypseRequest-Class) instance. |

## Build()

Builds the query and provides a [ApicalypseRequest](ApicalypseRequest-Class) instance.

### Returns

[ApicalypseRequest](ApicalypseRequest-Class)

A new instance of `ApicalypseRequest` used to send the query to the API.

### Example

Get the request instance.

```csharp
var builder = new RequestBuilder<ApiModel.Person>();
// Prepare the query

var request = builder.Build();
```