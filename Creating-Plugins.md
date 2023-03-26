# Overview
Plugins for Mars are compiled C# class libraries (DLLs). For installation, see [Installing Plugins](https://github.com/Spar0w/project-mars/wiki/Installing-Plugins). 

> ⚠ If a plugin has a dependency that the main server and client programs do not import, the plugin will fail to load.

# Creation
1. Create a new C# class library project using .NET 6.0 - `dotnet new classlib`
> When you run an SDK command, [the SDK uses the latest installed version](https://learn.microsoft.com/en-us/dotnet/core/versions/selection#the-sdk-uses-the-latest-installed-version).
2. 