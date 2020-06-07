> Namespace : `Apicalypse.DotNet.Attributes`<br/>
> Inheritance : [Object](https://docs.microsoft.com/fr-fr/dotnet/api/system.object?view=netstandard-2.1) -> [Attribute](https://docs.microsoft.com/fr-fr/dotnet/api/system.attribute?view=netstandard-2.1) -> ExcludeAttribute

This attribute allows the [RequestBuilder&lt;T&gt;.Select&lt;TSelect&gt;()](RequestBuilder.Select-Method#selecttselect) method to identifiy the properties that should not be added to the list of selected properties. 

```csharp
class Person
{
    public string FirstName { get; set; }
    public Job CurrentJob { get; set; }
}
```

If you use the [RequestBuilder&lt;T&gt;.Select&lt;TSelect&gt;()](RequestBuilder.Select-Method#selecttselect) method :

```csharp
builder.Select<Person>();
```

the fields statement will be : `fields first_name,current_job;`

> The `current_job` property is included as-is witch will result in a value containing an object with a single Id property.

If we add the `Exclude` attribute to the `CurrentJob` property :

```csharp
class Person
{
    public string FirstName { get; set; }
    [Exclude]
    public Job CurrentJob { get; set; }
}
```

the fields statement will be : `fields first_name;`

> **Note :** the `current_job` field in the first example is simply removed.