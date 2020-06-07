> Namespace : `Apicalypse.DotNet`<br/>
> Inheritance : [Object](https://docs.microsoft.com/fr-fr/dotnet/api/system.object?view=netstandard-2.1) -> ApicalypseRequest

This class is used to call the API when the request has been built by the [RequestBuilder<T>](RequestBuilder-Class).

```csharp
var builder = new RequestBuilder<SomeApiModel>();
// Prepare the query
ApicalypseRequest request = builder.Build();
```

> **Note :** You can't create an instance of `ApicalypseRequest` on yourself. You **must** use the [Build](RequestBuilder.Build-Method.md) method of the [RequestBuilder<T>](RequestBuilder-Class).

### Properties

This class does not provide any public properties.

### Methods

| Method | Description |
| -- | -- |
| [Send](ApicalypseRequest.Send-Method) | Sends the query to the targetted API |