First of all you will need to install the library, more info [here](Installation).

Before we start let's have a look on our models.

We will have to have some classes from the API models.

```csharp
namespace API.Models
{
    public class Person
    {
        public ulong Id { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public int Age { get; set; }
        public bool IsMarried { get; set; }
        public int NbChildren { get; set; }
        public Job CurrentJob { get; set; }
        public IEnumerable<String> MasteredTechnologies { get; set; }
    }

    public class Job
    {
        public ulong Id { get; set; }
        public string Title { get; set; }
        public string Slug { get; set; }
    }
}
```

We also need our application model counterparts for those Api models

```csharp
namespace MyApp.Models
{
    public class Person
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public Job CurrentJob { get; set; }
    }

    public class Job
    {
        public string Title { get; set; }
    }
}
```

> **Note :** in our App class we decided that not all the properties from the API model where relevant, so we do not set them.

Once the library is installed, add this includes where you need to reference it :

```csharp
include Apicalypse.DotNet;
```

You may want to add extensions to support fully the arrays comparison in the Where() method.

```csharp
include Apicalypse.DotNet.Extensions;
```

Then instanciate the [RequestBuilder<T>](RequestBuilder-Class).

```csharp
var builder = new RequestBuilder<API.Models.Person>();
```

The [RequestBuilder&lt;API.Models.Person&gt;()](RequestBuilder-Class.md) constructor creates a new instance of th builder using the API model `Person` as generic to feed the various methods predicates to build the query.

And start preparing the query :

```csharp
builder
    .Select<MyApp.Models.Person>()
    .Where(p => 
        p.Age > 20
        && p.Age < 40
        && new [] { 2,3 }.Contains(p.NbChildren)
        && new [] { "c#", ".Net Core", "Apicalypse" }.IsContainedIn(p.MasteredTechnologies)
    )
    .OrderBy(p => p.FirstName)
    .OrderByDescending(p => p.Age)
    .Take(20)
    .Skip(40);
```

An alternative for the select part is to use the [Select(Expression&lt;Func&lt;T, object&gt;&gt;)](#selectexpressionfunct-object-predicate) method :

```csharp

builder
    .Select(p => new {
        p.FirstName,
        p.LastName,
        p.CurrentJob
    })
    // the rest of the query
```

A little bit of explainations :

The [Select&lt;MyApp.Models.Person&gt;()](RequestBuilder.Select-Method#selecttselect) method sets the fields to be selected by the query with all public properties of the Application model `Person`. More [here](RequestBuilder.Select-Method).

The [Where(predicate)](RequestBuilder.Where-Method) set the filters to apply in the `where` clause of the query. More [here](RequestBuilder.Where-Method).

> **Note :** The [IEnumerable&lt;T&gt;.IsContainedIn(IEnumerable&lt;T&gt;)](IEnumerableExtensions.IsContainedIn-Method.md) method is an extension method that need the `Apicalypse.Extensions` assembly to be included.

> **Note :** The [Where(predicate)](RequestBuilder.Where-Method) method supports lots of comparison operations. Have a look [here](RequestBuilder.Where-Method#comparison-operations) to get the list.

The [OrderBy(predicate)](RequestBuilder.OrderBy-Method.md) and [OrderByDescending(predicate)](RequestBuilder.OrderByDescending-Method.md) sets the `sort` statement of the query.

The [Take(count)](RequestBuilder.Take-Method.md) and [Skip(count)](RequestBuilder.Skip-Method.md) methods sets the pagination with respectively the `limit` and `offset` statements of the query.

In the Apicalypse synthax this query will result in :

```
select first_name,last_name,current_job;
where age > 20 & age < 40 & nb_children = (2,3) & mastered_technologies = ["c#",".Net Core","Apicalypse"];
sort first_name,age desc;
limit 20;
offset 40;
```

> **Note :** with this query the current_job field will return an object with only the Id field set.

The `CurrentJob` property will be a problem here (see above *note*).

To get all the fieds from the `MyApp.Models.Job` class we will add the `Include` attribute to the property in `MyApp.Models.Person` class :

```csharp
// We include the extensons assembly where the attribute is
using Apicalypse.Extensions;

    public class Person
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
        [Include]
        public Job CurrentJob { get; set; }
    }
```

We could also use the alternative :

```csharp
builder
    .Select(p => new {
        p.FirstName,
        p.LastName,
        p.CurrentJob.Title
    })
    // the rest of the query
```
The resulting query will then be :

```
select first_name,last_name,current_job.title;
where age > 20 & age < 40 & nb_children = (2,3) & mastered_technologies = ["c#",".Net Core","Apicalypse"];
sort first_name,age desc;
limit 20;
offset 40;
```

Finally we can send the request. For that we will first get an [ApicalypseRequest](ApicalypseRequest-Class) instance by using the [Build()](RequestBuilder.Build-Method) method and then send the request using our own [HttpClient](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient?view=netstandard-2.1).

```csharp
// Get the ApicalypseRequest
var request = builder.Build();
HttpResponseMessage response;

using(var client = new HttpClient())
{
    // Set the path to the API
    client.BaseAddress = "https://api.contoso.com/v1";
    // Adds any auth mechanism needed
    client.DefaultRequestHeaders.Add("api-key", "SomeApiKey");
    // the second parameter is the endpoint for the query, here resulting in url https://api.contoso.com/v1/persons
    response = await request.Send(client, "persons");
}

if(response.IsSuccessStatusCode)
{
    // Do your magic here
}
else
{
    // something went wrong
}
```

You could also get directly a list of `MyApp.Models.Person` instances from the query :
 
```csharp
// Get the ApicalypseRequest
var request = builder.Build();
IEnumerable<MyApp.Models.Person> result;

using(var client = new HttpClient())
{
    // Set the path to the API
    client.BaseAddress = "https://api.contoso.com/v1";
    // Adds any auth mechanism needed
    client.DefaultRequestHeaders.Add("api-key", "SomeApiKey");
    // the second parameter is the endpoint for the query, here resulting in url https://api.contoso.com/v1/persons
    // the generic passed in the send query indicates the type of objects the result will contain
    result = await request.Send<MyApp.Models.Person>(client, "persons");
}

if(response.IsSuccessStatusCode)
{
    // Do your magic here
}
else
{
    // something went wrong
}
```

If you wish to search on the default column(s) fields:

```csharp
builder
    .Select<MyApp.Models.Person>()
    .Search("Doe")
    .OrderBy(p => p.FirstName)
    .OrderByDescending(p => p.Age)
    .Take(20)
    .Skip(40);
```

You can also get all the fields from the API model by ommitting the select :

```csharp
builder
    .Search("Doe")
    .OrderBy(p => p.FirstName)
    .OrderByDescending(p => p.Age)
    .Take(20)
    .Skip(40);
```