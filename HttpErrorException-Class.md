> Namespace : `Apicalypse.DotNet.Exceptions`<br/>
> Inheritance : [Object](https://docs.microsoft.com/fr-fr/dotnet/api/system.object?view=netstandard-2.1) -> [Exception](https://docs.microsoft.com/fr-fr/dotnet/api/system.exception?view=netstandard-2.1) -> HttpErrorException

Exception thrown when the HTTP call to the API failed.

```csharp
try {
    var persons = await (new RequestBuilser<API.Models.Person>())
        // Prepare request
        .Build()
        .Send<MyApp.Models.Person>(httpClient, "persons");
}
catch (HttpErrorException e)
{
    // Handle the exception
}
```

### Properties

`StatusCode` [HttpStatusCode]([CaseContract-Enum](https://docs.microsoft.com/fr-fr/dotnet/api/system.net.httpstatuscode?view=netstandard-2.1))

The status code returned by the failed request.

Default to [CaseContract.SnakeCase](CaseContract-Enum#snakecase)

### Methods

No method for that class.