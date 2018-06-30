# Publish

```
dotnet publish .\src\Core2D.Avalonia\Core2D.Avalonia.csproj -r win-x64 -c Release -f netcoreapp2.1 -p:CoreRT=True
```

# Run

```
.\src\Core2D.Avalonia\bin\AnyCPU\Release\netcoreapp2.1\win-x64\publish\Core2D.Avalonia.exe
```

# Status

```
Unhandled Exception: System.PlatformNotSupportedException: Operation is not supported on this platform.
   at Internal.Runtime.Augments.RuntimeThread.TrySetApartmentState(ApartmentState) + 0x1c
   at Core2D.Avalonia.Program.Main(String[]) + 0x34
   at Core2D.Avalonia!<BaseAddress>+0x14ebc56
```