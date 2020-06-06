Sends the query to the targetted API

> **Note :** Each call to a `Send` method starts a new call to the API.

## Overloads

| Method | Description |
| -- | -- |
| [Send(HttpClient, string)](#sendhttpclient-string) | Sends the query throught the http client from first parameter to the endpoint defined as second parameter. |
| [Send&lt;T&gt;(HttpClient, string)](#sendthttpclient-string) | Sends the query throught the http client from first parameter to the endpoint defined as second parameter. Returns a list of instances of `T` is succesfull |

## Send(HttpClient, string)

Sends the query to the targetted API

### Parameters

`httpClient` [HttpClient](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient?view=netstandard-2.1)

The http client to be used to send the request.

`endpoint` [string](https://docs.microsoft.com/fr-fr/dotnet/api/system.string?view=netstandard-2.1)

The endpoint added to the `BaseAddress` of the http client to compute the API endpoint URL.

### Returns

[Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks?view=netstandard-2.1)&lt;[HttpResponseMessage](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpresponsemessage?view=netstandard-2.1)&gt;

The task that will eventually return the http response message.

### Example

Send a query to an API.

```csharp
var builder = new RequestBuilder<ApiModel.Person>();
// prepare the query

var request = builder.Build();
HttpResponseMessage response;

using(var client = new HttpClient())
{
    client.BaseAddress("https://api.contoso.com");
    client.DefaultRequestHeaders.Add("api-key", "someapikey");
    response = request.Send(client, "persons"); // endpoint url will be "https://api.contoso.com/persons"
}

if(response.IsSuccessStatusCode)
{
    // do your magic here
}
```

## Send&lt;T&gt;(HttpClient, string)

Sends the query to the targetted API and returns an list of objects of `T` class matching the query filters.

### Type parameters

`T` (*instanciable*) The class to be returned by deserializing the response content. 


### Parameters

`httpClient` [HttpClient](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient?view=netstandard-2.1)

The http client to be used to send the request.

`endpoint` [string](https://docs.microsoft.com/fr-fr/dotnet/api/system.string?view=netstandard-2.1)

The endpoint added to the `BaseAddress` of the http client to compute the API endpoint URL.

### Returns

[Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks?view=netstandard-2.1)&lt;[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=netstandard-2.1)&lt;[T](#type-parameters)&gt;&gt;

The task that will eventually return the deserialized list of objects.

### Example

Send a query to an API and get a list of `ClientModel.Person` results.

```csharp
var builder = new RequestBuilder<ApiModel.Person>();
// prepare the query

var request = builder.Build();
IEnumerable<ClientModel.Person> persons;

using(var client = new HttpClient())
{
    client.BaseAddress("https://api.contoso.com");
    client.DefaultRequestHeaders.Add("api-key", "someapikey");
    persons = request.Send<ClientModel.Person>(client, "persons"); // endpoint url will be "https://api.contoso.com/persons"
}

foreach(var person in persons)
{
    // do your magic here
}
```