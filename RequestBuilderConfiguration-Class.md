> Namespace : `Apicalypse.DotNet.Configuration`<br/>
> Inheritance : [Object](https://docs.microsoft.com/fr-fr/dotnet/api/system.object?view=netstandard-2.1) -> RequestBuilderConfiguration

Provides configuration for the [RequestBuilder&lt;T&gt;](RequestBuilder-Class.md).

```csharp
var configuration = new RequestBuilderConfiguration
{
    CaseContract = CaseContract.CamelCase
};
```

### Properties

`CaseContract` [CaseContract](CaseContract-Enum)

The case to be used for the query fields.

The fields for query sent to the API for all statements will be converted to the selected case. 

Default to [CaseContract.SnakeCase](CaseContract-Enum)

### Methods

No method for that class.