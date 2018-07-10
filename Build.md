## Building Core2D

First, clone the repository or download the latest zip.
```
git clone https://github.com/wieslawsoltes/Core2D.git
git submodule update --init --recursive
```

### Build using IDE

* [Visual Studio Community 2017](https://www.visualstudio.com/pl/vs/community/) for `Windows` builds.

Open `Core2D.sln` in selected IDE and run `Build` command.

### Build on Windows using script

Open up a Powershell prompt and execute the bootstrapper script:
```PowerShell
PS> .\build.ps1 -BuildSources -TestSources -PackSources -BuildApps -PublishApps -CopyRedist -ZipApps
```

### Build on Linux/OSX using script

Open up a terminal prompt and execute the bootstrapper script:
```PowerShell
$ pwsh -File build.ps1 -BuildSources -TestSources -BuildApps -DisabledFrameworks net461
```

### Build using .NET Core

* [.NET Core](https://www.microsoft.com/net/download/core) for `Windows`, `Linux` and `macOS` builds.

Open up a Powershell prompt and execute:
```PowerShell
cd src/Core2D.Avalonia
dotnet restore
dotnet build
```

Open up a terminal prompt and execute:
```Bash
cd src/Core2D.Avalonia
dotnet restore
dotnet build
```

### Publishing self-contained .NET Core application

You can publish self-contained `Core2D` application and all of its dependencies for one of the [.NET Core supported runtimes](https://docs.microsoft.com/en-us/dotnet/articles/core/rid-catalog). Below are few command-line examples.

Open up a Powershell prompt and execute:
```PowerShell
cd src/Core2D.Avalonia
dotnet restore
dotnet publish -r win7-x64 -o win7-x64
```

Open up a Powershell prompt and execute:
```PowerShell
cd src/Core2D.Avalonia
dotnet restore
dotnet publish -r win7-x86 -o win7-x86
```

Open up a terminal prompt and execute:
```Bash
cd src/Core2D.Avalonia
dotnet restore
dotnet publish -r ubuntu.14.04-x64 -o ubuntu.14.04-x64
```

## Package Sources

* https://api.nuget.org/v3/index.json
* https://www.myget.org/F/avalonia-ci/api/v2
* https://www.myget.org/F/xamlbehaviors-nightly/api/v2
* https://www.myget.org/F/panandzoom-nightly/api/v2
* https://www.myget.org/F/dock-nightly/api/v2
* https://ci.appveyor.com/nuget/portable-xaml

## SkiaSharp

The `libSkiaSharp.dll` from SkiaSharp package requires [Microsoft Visual C++ 2015 Redistributable](https://www.microsoft.com/en-us/download/details.aspx?id=52982) installed or included as part of distribution. License terms for redistributable
[MICROSOFT SOFTWARE LICENSE TERMS, MICROSOFT VISUAL STUDIO COMMUNITY 2015](https://www.visualstudio.com/en-us/support/legal/mt171547) and information about [Distributable Code for Microsoft Visual Studio 2015](https://www.visualstudio.com/en-us/downloads/2015-redistribution-vs.aspx).

### Required Visual C++ Runtime Files

Projects referencing `SkiaSharp` require `Visual C++ Runtime Files` from `Visual Studio Community 2017`.

#### x86 Platform

```
c:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Redist\MSVC\14.14.26405\x86\Microsoft.VC150.CRT\msvcp140.dll
c:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Redist\MSVC\14.14.26405\x86\Microsoft.VC150.CRT\vcruntime140.dll
```

#### x64 Platform

```
c:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Redist\MSVC\14.14.26405\x64\Microsoft.VC150.CRT\msvcp140.dll
c:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Redist\MSVC\14.14.26405\x64\Microsoft.VC150.CRT\vcruntime140.dll
```