The is the entry point of the library. Whenever you need to call an API using the Apicalypse query language, you will need an instance of the `RequestBuilder`.

```csharp
var builder = new RequestBuilder<SomeApiModel>();
```

the `T` generic in the constructor is a class from the API model.

> **Note :** the generic is *should not* be a class from your application model. Unless your application model matches the API model.

### Properties

This class does not provide any public properties.

### Methods

| Method | Description |
| -- | -- |
| [Select](https://github.com/Kuchulem/Apicalypse.DotNet/wiki/RequestBuilder.Select-Method) | Sets the fields to select in the query |
