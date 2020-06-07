> Namespace : `Apicalypse.DotNet.Configuration`<br/>
> Inheritance : [Object](https://docs.microsoft.com/fr-fr/dotnet/api/system.object?view=netstandard-2.1) -> [ValueType](https://docs.microsoft.com/fr-fr/dotnet/api/system.valuetype?view=netstandard-2.1) -> [Enum](https://docs.microsoft.com/fr-fr/dotnet/api/system.enum?view=netstandard-2.1) -> CaseContract

An enum difining cases contracts in [RequestBuilderConfiguration](RequestBuilderConfiguration-Class).

| Field | Description | Exemple |
| -- | -- | -- |
| `SnakeCase` | Sets the case contract to snake case : lower case with words separated by underscores  | `some_snake_case_string` |
| `CamelCase` | Sets the case contract to camel case : no separation between words, first letter of each word (except the first one) in upper case | `someCamelCaseString` |
| `PascalCase` | Sets the case contract to pascal case : no separation between words, first letter of all words in upper case | `SomePascalCaseString` |