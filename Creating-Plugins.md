# Overview
Plugins for Mars are compiled C# class libraries (DLLs). For installation, see [Installing Plugins](https://github.com/Spar0w/project-mars/wiki/Installing-Plugins). 

> ⚠ If a plugin has a dependency that the main server and client programs do not import, the plugin will fail to load.

# Creation
1. Create a new C# class library project using .NET 6.0 - `dotnet new classlib`
> When you run an SDK command, [the SDK uses the latest installed version](https://learn.microsoft.com/en-us/dotnet/core/versions/selection#the-sdk-uses-the-latest-installed-version).

You can change the .NET version in the csproj file by setting `TargetFramework` to `net6.0`.

2. Import `MarsClient.Plugins` as a dependency. In Visual Studio under the "Solution Explorer", right click "Dependencies" and import the compiled latest `MarsClient.Plugins.dll` file.
3. Specify `using MarsClient.Plugins` in your class file.
4. Create a class that derives from `Plugin` - `class MyPlugin : Plugin`
5. Override the `Name`, `Author`, and `Version` parameters:
```
 public override string Name => "ChromeOpener";
 public override string Author => "Damir Hajrovic";
 public override string Version => "v1";
```
6. Define a new `public` method for a command that returns a `IDictionary<string, dynamic>` with any number of arguments. 
7. Define a new `CommandAttributes` attribute for the method: `[CommandAttributes("MethodName", arguments = 0, description = "Method description.")]`
8. Use the `MarsClient.Plugins.Plugin.CreateReturnDict` method to help create the expected return values. A status of `0` indicates success.
9. Compile the class library and install.