Every contribution is welcome.

If you see any missing feature or need to fix a bug, feel free to clone the project and create a new branch.

> **Summary**
> - [Branch naming](#branch-naming)
> - [Contributions prerequisites](#contributions-prerequisites)
> - [Code conventions](#code-conventions)
>   - [Definitions](#definitions)
>   - [Case](#case)
>   - [Variables](#variables)
>   - [Classes](#classes)
>   - [Properties](#properties)
>   - [Methods](#methods)

### Branch naming

Here is the convention we wish to use for branch naming :

- Only one feature or fix per branch
- Each contribution should be the result of an [issue](https://github.com/Kuchulem/Apicalypse.DotNet/issues)
- Branches that add a new feature are prefixed with `feature/`. ie for a feature to handle xml responses : `feature/handle-xml-response`
- Branches that fix a bug are prefixed with `fix/`. ie for a fix on wrongly handled `where` statement : `fix/where-array-greater-than`

### Contributions prerequisites

- Every contribution must be linked to an issue accepted by the owners
- When solving an issue associate your branch with the issue
- Every contribution is solved throught a pull request that should reference the targeted issue.
- Pull requests are reviewed and accepted by the repository's owner.

### Code conventions

Here is some code conventions (not exhautive). I will take the liberty to delay contributions (with comments) for conventions that are not explicited there.

Please take a look at the code if you are unsure of the convention to apply to a particular case.

#### Definitions

| Term | Definition |
| -- | -- |
| Naming | Referes to the way to name an artefact from the code (variables, methods, classes) |
| Camel Case | Referes to a way of writing the artifacts names. Camel case has no space between words and in lower case, all words except for the first one start with an upper case, the first word is in lower case. ie : `camelCaseName` |
| Pascal Case | Referes to a way of writing the artifacts names. Pascal case has no space between words and in lower case, all words start with an upper case. ie : `PascalCaseName` |
| Snake Case | Referes to a way of writing the artifacts names. Snake case has an underscore (`_`) between words and in lower case. ie : `snake_case_name` |

#### Case

Default cases for the code are *camel case* and *pascal case*.

*Snake case* should not be used in code.

Consider accronymes (like `API` or `FBI`) as a single word. Therefore in *camel case* or *pascal case* they should be written in lower case (except for first letter when applyable). ie : `apiCamelCase`, `camelCaseApi`, `ApiPascalCase` and `PascalCaseApi`. 

#### Variables

Variables are written in *Camel Case*. ie : `wellWrittenVariableName`.

If the variable is initialised when declared (not `null`), declare it with the `var` keyword if the type is explcite.

If the varialbe is not initialized on declaration declare it with its type.

```csharp
var count = 3; // OK
int count = 3; // wrong. 3 is explicit for an int

long count  = 3;// OK : 3 is explicit for an int, not a long.

int count; // OK
count = 3; // actually prefere a one line declaration + initialisation : var count = 3;

var count = SomeArray.Count(); // OK type is explicite

var count = SomeObject.SomeUnexplicitMethod(); // wrong, the method name does not refer to a number. In this case prefere renaming the method if possible

int count = SomeArray.Count(); // wrong Count is explicit for ints
long count = SomeArray.Count(); // OK if for a cast as long but prefere to type of the method
```

Variables that are declared but not initialized must be declared at the start of their scope (method body, if/else condition body, etc.) 

#### Classes

Declare only one class per file.

Classes are declared in *pascal case*.

In a class, declare artifiacts in this order :

1. private constants
2. public constants
3. private readonly properties
4. private properties
5. protected properties
6. public properties
7. constructors
   1. parameterless constructor
   2. other constructors
8. public methods
9.  protected methods
10. private methods

Example :

```csharp
namespace Apicalypse.DotNet
{
    public class SomeNewClass
    {
        // 1. private constants
        private const string PrivateConstant = "foo";
        // 2. public constants
        public const string PublicConstant = "bar";
        // 3. private readonly properties
        private readonly string readOnlyProp;
        // 4. private properties
        private string PrivateString;
        // 5. protected properties
        protected string ProtectedString;
        // 6. public properties
        public string PublicString;
        // 7. constructors
        public SomeNewClass()
        {
        }

        public SomeNewClass(string someParam)
        {
        }
        // 8. public methods
        public string PublicMethod()
        {
        }
        // 9. protected methods
        protected string ProtectedMethod()
        {
        }
        // 10. private methods
        private string PrivateMethod()
        {
        }
    }
}
```

#### Properties

Class properties of any accessibility except for `readonly` are written in *pascal case*.

`private readonly` properties are written in *camel case*.

No property may start with a leading `_`.

Prefere initialization of properties in the constructor instead of on their decalration.

Properties initialized by a contructor parameter should be `readonly` unless they are to be modified later. Both the property and paramter should share the same name with the same case.

Example :

```csharp
namespace Apicalypse.DotNet
{
    public class SomeNewClass
    {
        private readonly myReadonlyProperty;
        private string MyPrivateProperty;
        protected string MyProtectedProperty;
        public string MyPublicProperty { get; set; }

        public SomeNewClass(string myReadonlyProperty)
        {
            this.myReadonlyProperty = myReadonlyProperty;
            MyPrivateProperty = "some initialization value";
        }
    }
}
```

#### Methods

Methods (any accessibility) are named in *Pascal Case*. ie : `WellWrittenMethodName()`.

If a method has multiple parameters and parameters with long names and/or long types (class names) prefere multiline declaration.

Examples :

```csharp
// OK : pascal case
public void SomeMethod() 
{
}

// wrong : camel case
public void wrongMethod() 
{
}

// OK
public void SomeMethod(int count, string search) 
{
}

// wrong long class names or parameters name, prefere multiline (see bellow)
public void SomeMethod(Some.Long.ClassName.That.TakesPlace takesPace, string stringToComputeForHavingAWonderfullResult)
{
}

// OK : same as before but on multiline
public void SomeMethod(
    Some.Long.ClassName.That.TakesPlace takesPace,
    string stringToComputeForHavingAWonderfullResult)
{
}
```

# Comments

Every public artifact (Class, method, property, etc.) should be commented.

For Classes the class itself can be ommited as long as the constructors are commented.

If code is explicit and well written, inner comments can be ommited.