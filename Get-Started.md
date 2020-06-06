This page explains how to install the library.

You can install it from the nuget package (from the package manager) witch is recommended or from the source as an embeded library.

## Nuget Package

This is the *recommended* method.

Choose **one** of the above methods.

### Visual studio GUI

1. Open the package manager for your project (or your solution if you need to install the library on multiple projects : right click -> `manage nuget packages`
2. In the `Install` tab, use the search input and type `Apicalypse.DotNet`
3. (if you are on the solution's package manager) select the projects on witch you want to install the lib in the right panel
4. Click on install in the right panel

### Packagre reference

In the `.csproj` file :

```xml
<PackageReference Include="Apicalypse.DotNet" Version="1.0.0-beta07" />
```

### Using the command line

Open your package manager console *Tools > Options > NuGet Package Manager > Package Sources*

#### Package manager

latest stable

```ps
Install-Package Apicalypse.DotNet 
```

particular version

```ps
Install-Package Apicalypse.DotNet -Version 1.0.0-beta07
```

#### .Net CLI

```ps
dotnet add package Apicalypse.DotNet
```

Particular version

```ps
dotnet add package Apicalypse.DotNet --version 1.0.0-beta07
```

## From the source

This is not recommended, unless ou want to edit the lib (please contribute) or need debugging.

Clone the repository :

```sh
git clone git@github.com:Kuchulem/Apicalypse.DotNet.git
```

Add the project to your solution in VisualStudio and add a reference to it in your own project.

If you prefere command line :

Add it to your solution

```sh
dotnet sln add ~/source/repo/Apicalypse.DotNet/Apicalypse.DotNet.csproj
```

Add a reference to the library

```sh
dotnet add Contoso.MyProject/Contoso.MyProject.csproj reference Apicalypse.DotNet/Apicalypse.DotNet.csproj
```