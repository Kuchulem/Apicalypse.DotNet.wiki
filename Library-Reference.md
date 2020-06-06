This page defines the public entry points for the library.

> **Table of Content**
> - [RequestBuilder&lt;T&gt;](#requestbuildert)
>   - [Properties](#requestbuildert-properties)
>   - [Methods](#requestbuildert-methods)
>   - [Example](#requestbuildert-example)
> - [ApicalipseRequest](#apicalipserequest)
>   - [Properties](#apicalipserequest-properties)
>   - [Methods](#apicalipserequest-methods)
>   - [Example](#apicalipserequest-example)

## RequestBuilder&lt;T&gt;

The is the entry point of the library. Whenever you need to call an API using the Apicalypse query language, you will need an instance of the `RequestBuilder`.

```csharp
var builder = new RequestBuilder<SomeApiModel>();
```

the `T` generic in the constructor is a class from the API model.

> **Note :** the generic is *should not* be a class from your application model. Unless your application model matches the API model.

### RequestBuilder&lt;T&gt; Properties

This class does not provide any public properties.

### RequestBuilder&lt;T&gt; Methods

#### Select(predicate)

##### Signature
```csharp
RequestBuilder<T> Select(Expression<Func<T, object>> predicate)
```

##### Returns

`RequestBuilder<T>` the instance of the request builder. Allowing to chain the methods.

##### Parameters

```csharp
Expression<Func<T, object>> predicate
```
A predicate returning either a property from the `T` generic

### RequestBuilder&lt;T&gt; Example

## ApicalipseRequest

### ApicalipseRequest Properties

### ApicalipseRequest Methods

### ApicalipseRequest Example

### Methods