> Namespace : `Apicalypse.DotNet.Exceptions`<br/>
> Inheritance : [Object](https://docs.microsoft.com/fr-fr/dotnet/api/system.object?view=netstandard-2.1) -> [Exception](https://docs.microsoft.com/fr-fr/dotnet/api/system.exception?view=netstandard-2.1) -> InvalidPredicateException

Exception thrown when an invalid predicate was used in [RequestBuilder&lt;T&gt;](RequestBuilder-Class.md).[Where()](RequestBuilder.Where-Method) method.

```csharp
try {
    var persons = await (new RequestBuilser<API.Models.Person>())
        .Where(p => p.PreviousJobTitles.Count()); // will throw a InvalidPredicateException
}
catch (InvalidPredicateException e)
{
    // Handle the exception
}
```

### Properties

`Body` [string](https://docs.microsoft.com/fr-fr/dotnet/api/system.string?view=netstandard-2.1)

The body of the predicate part that caused the exception. 

### Methods

No method for that class.