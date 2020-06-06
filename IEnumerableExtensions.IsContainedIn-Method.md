Checks if the values of the caller array are all present in another array.

> **Note :** Although functionnal this method was designed as a helper for array compapirson in [RequestBuilder.Where](RequestBuilder.Where-Method) method.

## Overloads

| Method | Description |
| -- | -- |
| [IsContainedIn(IEnumerable<T>)](#iscontainedinienumerablet) | Checks if the values of the caller array are all present in another array. |

## IsContainedIn(IEnumerable<T>)

Checks if the values of the caller array are all present in another array.

### Parameters

`value` [IEnumerable<T>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=netstandard-2.1)

The array in witch to look for the caller values.

### Returns

[bool](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=netstandard-2.1)

Wether all values are present or not.

### Example

Cheks the values of an array

```csharp
var source = new [] {1, 2, 3};
// All 1, 2, and 3 digits are in myArray
var myArray = new [] {1, 4, 35, 2, 3};

var result = source.IsContainedIn(myArray); // result == true;
```


```csharp
var source = new [] {1, 2, 3};
// The digit 3 is not in myArray
var myArray = new [] {1, 4, 35, 2};

var result = source.IsContainedIn(myArray); // result == false;
```

