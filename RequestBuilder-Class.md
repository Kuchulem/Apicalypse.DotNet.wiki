The is the entry point of the library. Whenever you need to call an API using the Apicalypse query language, you will need an instance of the `RequestBuilder`.

```csharp
var builder = new RequestBuilder<SomeApiModel>();
```

> **Note :** the generic is *should not* be a class from your application model. Unless your application model matches the API model.

### Type parameters

`TSelect`
The type class from the model of the API to be called.

### Properties

This class does not provide any public properties.

### Methods

| Method | Description |
| -- | -- |
| [Select](RequestBuilder.Select-Method) | Sets the fields to select in the query. Correspond to the `fields` statement |
| [Exclude](RequestBuilder.Exclude-Method) | Defines the fields to exclude from the query response. Correspond to the `exclude` statement |
| [Where](RequestBuilder.Where-Method) | Defines the filters to apply to the query. Correspond to the `where` statement |
| [OrderBy](RequestBuilder.OrderBy-Method) | Adds an ascending order by to the query results. Correspond to the `sort` statement |
| [OrderByDescending](RequestBuilder.OrderByDescending-Method) | Adds an descending order by to the query results. Correspond to the `limit` statement with a `desc` modifier |
| [Search](RequestBuilder.Search-Method) | Adds a search filter to the query. Correspond to the `search` statement |
| [Take](RequestBuilder.Take-Method) | sets the number of elements to get from the query. Correspond to the `limit` statement |
| [Skip](RequestBuilder.Skip-Method) | Sets the offset from witch to start returning data from the query. Correspond to the `offset` statement |
| [Build](RequestBuilder.Build-Method) | Builds the query and provides a `ApicalypseRequest` instance |