> Namespace : `Apicalypse.DotNet.Attributes`<br/>
> Inheritance : [Object](https://docs.microsoft.com/fr-fr/dotnet/api/system.object?view=netstandard-2.1) -> [Attribute](https://docs.microsoft.com/fr-fr/dotnet/api/system.attribute?view=netstandard-2.1) -> IncludeAttribute

This attribute allows the [RequestBuilder&lt;T&gt;.Select&lt;TSelect&gt;()](RequestBuilder.Select-Method#selecttselect) method to identifiy the properties of linked entities and add their own properties to the list of selected properties. 

```csharp
class Job
{
    public string Designation { get; set; }
    public string Slug { get; set; }
}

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

If we add the `Include` attribute to the `CurrentJob` property :

```csharp
class Person
{
    public string FirstName { get; set; }
    [Include]
    public Job CurrentJob { get; set; }
}
```

the fields statement will be : `fields first_name,current_job.designation,current_job.slug;`

> **Note :** the `current_job` in the first example is replaced by the two fields for its properties. The resulting value will be an object with the two properties set.