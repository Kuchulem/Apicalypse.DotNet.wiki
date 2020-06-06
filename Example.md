Let's see ow to use the library.

For the demonstration, we will call the [IGDB API](https://api-docs.igdb.com/).

IGDB is a database for video games. It provides tons of informations and is well featured.

For a fully implemented sample about that API see my [IGDB.DotNet library](https://github.com/Kuchulem/IGDB.DotNet).

> **Table of Content**
> - [Prerequisites](#prerequisites)
> - [Instantiation](#instantiation)
> - [Preparing a query](#preparing-a-query)
> - [Sending the query](#sending-the-query)
> - [Put it all together](#put|it-all-together)

## Prerequisites

You will need in your project the endpoint models classes for the API you wish to call.

This API defines multiple classes for its endpoints. Let's define one of them : `Artwork`

```csharp
public class Artwork
{
    public ulong Id { get; set; }
    public bool AlphaChannel { get; set; }
    public bool Animated { get; set; }
    public Game Game { get; set; }
    public int Height { get; set; }
    public string ImageId { get; set; }
    public string Url { get; set; }
    public int Width { get; set; }
    public string Checksum { get; set; }
}
```

This class will be our basis to create the queries to the API.

It uses a `Game` class witch will be defined this way :

```csharp
public class Game
{
    public ulong Id { get; set; }
    public string Name { get; set; }
    public string Slug { get; set; }
    public int MinAge { get; set; }
    public double Rating { get; set; }
    public IEnumerable<Game> 
}
```

> Note that that class is not from your application model, but from the API. Eventually they could look the same but you may not need everything from the API model. 

This is optional but you may need a *client side* representation of the API model.

For the artwork this would look like :

```csharp
public class ArtworkClient
{
    public string Url { get; set; }
    public bool AlphaChannel { get; set; }
    public int Height { get; set; }
    public int Width { get; set; }
}
```

> This model will be used 

## Instantiation

The first step is to instanciate the request builder with the API model you wish to query.

```csharp
using Apicalypse.DotNet;

var builder = new RequestBuilder<Artwork>();
```

## Preparing a query

On you have your builder you can prepare a query.

Here is a query example that will be posted in an http request body :

```
fields AlphaChannel,Url,Width,Height;
exclude Game;
where ImageId = "Foo";
limit 8;
offset 2;
sort Url desc;
search "bar";
```

Note that the `exclude` statement is useless unless the `fields` contains `*`.

> The usage of the `RequestBuilder` is very similare with the usage of the `Linq` library.

Here is the builder methods corresponding to each query statement.

| Statement | Method(s) | ref
| -- | -- | -- |
| `fields` | `Select(Expression<Func<T, object>>)` | [Fields with predicate](#fields-with-predicate) |
| | `Select<TSelect>()` | [Fields with generic](#fields-with-generic) |
| `exclude` | `Exclude(Expression<Func<T, object>>)` | [Exclude](#exclude) |
| `where` | `Where(Expression<Func<T, bool>>)` | [Where](#where) |
| `limit` | `Take(int)` | [Pagination](#pagination) |
| `offset` | `Skip(int)` | [Pagination](#pagination) |
| `sort` | `OrderBy(Expression<Func<T, object>>)` | [Sorting](#sorting) |
|  | `OrderByDescending(Expression<Func<T, object>>)` | [Sorting](#sorting) |
| `search` | `Search(string)` | [Search](#search) |

### Fields

To select a list of fields two ways are available. You can either explicitly list the fields with a predicate or use a class with the needed fields as public properties.

#### Fields with predicate

Call the `Select(Expression<Func<T, object>>)` method from your builder :

```csharp
builder.Select(a => a.Url); // will result in the statement `fields url;`
```

To select multiple fields :

```csharp
builder.Select(a => new {
    a.Url,
    a.AlphaChannel,
    a.Height,
    a.Width
}); // will result in the statement `fields url,alpha_channel,height,width;`
```

#### Fields with generic

This id by far the simplier method. You will need the *client side* model defined in [prerequisites](#prerequisites).


Then call the `Select<TSelect>()` with your class as the `TSelect` generic.

```csharp
builder.Select<ArtworkClient>(); // will result in the statement `fields url,alpha_channel,height,width;`
```

### Excludes

The statement exclude is used with the `Exclude(Expression<Func<T, object>>)` method :

```csharp
builder.Exclude(a => a.Game);
```

You can exclude multiple fields :

```csharp
builder.Exclude(a => new {
    a.Game,
    a.Checksum
});
```

### Where

The where statement will filter the results.

Just call the `Where(Expression<Func<T,bool>>)` method. The `T` generic if the API model you passed on the builder constructor.

Example :

```csharp
builder.Where(a => a.ImageId == "Foo"); // will result in the predicate `where image_id = "Foo";`
```

You can filter on multiple fields with `&&` and `||` as well as using binary operators : `>=`, `<`, ...

```csharp
builder.Where(a => a.Height > 40 || a.Width > 40);
```

### String comparison

> Note that https://apicalypse.io does not provide fully featured string comparison synthax. The way they are defined may vary for an API to another. The string comparison feature may even not exist.
>
> For that version of the lib we based the string comparison on what [IGDB](https://api-docs.igdb.com/#filters) provides
>
> On a future release that part will be subject to configuration

You can use those string comparison methods :

```csharp
builder.Where(a => a.ImageId.Contains("Foo"))
// >> : where image_id = *"Food"*;
builder.Where(a => a.ImageId.StartsWith("Foo"))
// >> : where image_id = "Food"*;
builder.Where(a => a.ImageId.EndsWith("Foo"))
// >> : where image_id = *"Food";

// you can use the second parameter for case insensitive variants.
builder.Where(a => a.ImageId.Contains("Foo", StringComparison.InvariantCultureIgnoreCase))
// >> : where image_id ~ *"Food"*; (case insensitive)

// note that for StringComparison enums, only the IgnoreCase part is relevant. The culture part is not used.
```

Eventually, the `!` unary operator works well :

```csharp
builder.Where(a => !a.ImageId.Contains("Foo"))
// >> : where image_id != *"Food"*;
```

### Arrays matchings

Apicalyse provide various ways to deal with array matching.

Use those array methods to deal with them :

```csharp
// Value is among values from an array
builder.Where(a => new [] { "Foo", "Bar", "Baz" }.Contains(a.ImageId));
// >> :  where image_id = ("Foo", "Bar", "Baz");

// Value is an array containing the three `"Foo", "Bar", "Baz"` values
builder.Where(a => new [] { "Foo", "Bar", "Baz" }.IsContainedIn(a.SomeStringArray));
// >> : where some_string_array = ["Foo", "Bar", "Baz"]

// Value is an array exactly matching another array
builder.Where(a => new [] { "Foo", "Bar", "Baz" }.Equals(a.SomeStringArray));
// >> : where some_string_array = {"Foo", "Bar", "Baz"}

```

> Note that you will need to include `Apicalypse.DotNet.Extensions` to get the `IsContainedIn` extension method

> Also note that, for now, this works only with `new [] {}` synthax **in** the predicate. If you use a variable you will experience strange behaviours.

Eventually you can use the `!` unary operator to invert the array comparisons.

```csharp
// Value is NOT among values from an array
builder.Where(a => !(new [] { "Foo", "Bar", "Baz" }.Contains(a.ImageId)));
// >> :  where image_id = !("Foo", "Bar", "Baz");
```

### Pagination

Apicalypse provides simple pagination machanics. You will need the `limit` and `offset` predicates and their methods `Take(int)` and `Skip(int)`.

```csharp
builder.Take(8) // >> : limit 8;
       .Skip(16) // >> : offset 16;
```

### Sorting

Sorting is provided by the `OrderBy(Expression<Func<T, object>>)` and `OrderByDescending(Expression<Func<T, object>>)` methods.

```csharp
builder.OrderByDescending(a => a.Height)
       .OrderBy(a => a.ImageId)
// >> : sort height desc,image_id;
```

As for `fields` you can provide multiple properties to sort at once :

```csharp
builder.OrderBy(a => new {
    a.Height,
    a.ImageId
});
// >> : sort height,image_id;
```

### Search

Use the `Search(string)` method to add a `search` statement :

```csharp
builder.Search("bar");
// >> : search "bar";
```

## Sending the query

Once the query is prepare, we will need to build it to get an `ApicalypseRequest` instance. Witch is what will be used to send the request.

```csharp
var request = builder.Build();
```

To send the request, we will use the `Send(HttpClient,string)` method of the request we got earlyer.

The sencond parameter `(string) endpoint` is the endpoint path to append to the url that should have already been set to the `HttpClient`.

```csharp
using(var client = new HttpClient() { BaseAddress = "https://basepath.to.api" })
{
    // prepare you http client with credentials or any required
    // auth methods
    // ...
    HttpMessageResponse response = request.Send(client, "artworks");
    if(response.IsSuccessStatusCode)
    {
        var content = await response.Content.ReadAsStringAsync();
        // do your magic here :)
    }
}
```

You can also use a generic to map the response content to the client class you used for the `Select<TSelect>()` method :

```csharp
IEnumerable<ArtworkClient> artworks = null;

using(var client = new HttpClient() { BaseAddress = "https://basepath.to.api" })
{
    // prepare you http client with credentials or any required
    // auth methods
    // ...
    artworks = request.Send<ArtworkClient>(client, "artworks");
}
```

## Put it all together

Let's have a look to a functionnal exemple with IGBD API.

```csharp

using(var client = new HttpClient() { BaseAddress = "https://api-v3.igdb.com" })
{
    // IGDB requires a user key header
    client.DefaultRequestHeaders.Add("user-key", "your personnal token");

    var artworks = (new RequestBuilder<Artwork>)
        .Select<ArtworkClient>()
        .Where(a => a.Height >= 1080 && a.Width >= 1920)
        .Take(10)
        .Skip(20)
        .OrderBy(a => a.Width)
        .Build()
        .Send<Artwork>(client, "artworks");

    foreach(var artwork in artworks)
        Console.WriteList($"Found {artwork.Url}");
}
```