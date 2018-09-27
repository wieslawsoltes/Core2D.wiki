* https://github.com/dotnet/corert
* https://dotnet.myget.org/feed/dotnet-core/package/nuget/Microsoft.DotNet.ILCompiler

# Publish

```
dotnet publish .\src\Core2D.UI.Avalonia\Core2D.UI.Avalonia.csproj -r win-x64 -c Release -f netcoreapp2.1 -p:CoreRT=True
```

# Run

```
.\src\Core2D.UI.Avalonia\bin\AnyCPU\Release\netcoreapp2.1\win-x64\native\Core2D.UI.Avalonia.exe
```

# SkiaSharp

Copy to publish directory:
```
copy c:\Users\%USERNAME%\.nuget\packages\skiasharp\1.60.0\runtimes\win7-x64\native\libSkiaSharp.dll src\Core2D.UI.Avalonia\bin\AnyCPU\Release\netcoreapp2.1\win-x64\native
```
```
copy c:\Users\$env:UserName\.nuget\packages\skiasharp\1.60.0\runtimes\win7-x64\native\libSkiaSharp.dll src\Core2D.UI.Avalonia\bin\AnyCPU\Release\netcoreapp2.1\win-x64\native
```

```
Unable to load DLL 'libSkiaSharp': The specified module could not be found.
   at Internal.Runtime.CompilerHelpers.InteropHelpers.FixupModuleCell(InteropHelpers.ModuleFixupCell*) + 0x77
   at Internal.Runtime.CompilerHelpers.InteropHelpers.ResolvePInvokeSlow(InteropHelpers.MethodFixupCell*) + 0x1c
   at SkiaSharp.SkiaApi.sk_path_new() + 0x37
   at SkiaSharp.SKPath..ctor() + 0x14
   at Avalonia.Skia.StreamGeometryImpl..ctor() + 0x18
   at Avalonia.Skia.PlatformRenderInterface.CreateStreamGeometry() + 0x14
   at Avalonia.Media.StreamGeometry.CreateDefiningGeometry() + 0x3a
   at Avalonia.Media.Geometry.get_PlatformImpl() + 0x1f
   at Avalonia.Media.StreamGeometry.Open() + 0x18
   at Avalonia.Media.StreamGeometry.Parse(String) + 0x36
   at Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1.ConvertFrom(ITypeDescriptorContext, CultureInfo, Object) + 0x49
   at Portable.Xaml.XamlObjectWriterInternal.GetCorrectlyTypedValue(XamlMember, XamlType, Object) + 0x281
```

# SharpDX

Does not work currently.

```
HRESULT: [0x800401F0], Module: [Unknown], ApiCode: [Unknown/Unknown], Message: Funkcja CoInitialize nie została wywołana.

   at SharpDX.Result.CheckError() + 0x2e
   at SharpDX.Utilities.CreateComInstance(Guid, Utilities.CLSCTX, Guid, ComObject) + 0x3c
   at SharpDX.WIC.ImagingFactory..ctor() + 0x81
   at Avalonia.Direct2D1.Direct2D1Platform.InitializeDirect2D() + 0x10a
   at Avalonia.Direct2D1.Direct2D1Platform.Initialize() + 0x9
   at Avalonia.Controls.AppBuilderBase`1.Setup() + 0xc1
   at Core2D.UI.Avalonia.Program.Main(String[]) + 0x2d6
```

# GetMonitorInfo

https://github.com/AvaloniaUI/Avalonia/issues/1923

Probably related to `WindowStartupLocation="CenterScreen"` being used for `Widnow`. Try removing all screen related code from Windows XAML like `WindowStartupLocation`.

You can set screen related properties from code-behind:
```C#
#if !_CORERT
            WindowStartupLocation = WindowStartupLocation.CenterScreen;
#endif
```

```
Unhandled Exception: System.Exception: Method '[Avalonia.Win32]Avalonia.Win32.Interop.UnmanagedMethods.GetMonitorInfo(native int,MONITORINFO)' requires non-trivial marshalling that is not yet supported by this compiler.
   at Avalonia.Win32.Interop.UnmanagedMethods.GetMonitorInfo(IntPtr, UnmanagedMethods.MONITORINFO) + 0x23
   at Avalonia.Win32.ScreenImpl.<>c__DisplayClass4_0.<get_AllScreens>b__0(IntPtr, IntPtr, Rect&, IntPtr) + 0x82
   at Core2D.Avalonia!<BaseAddress>+0x1475a4b
```

# Menus

Menus and window maximizing also does not work with CoreRT.

```
Unhandled Exception: System.Exception: Method '[Avalonia.Win32]Avalonia.Win32.Interop.UnmanagedMethods.GetMonitorInfo(native int,MONITORINFO)' requires non-trivial marshalling that is not yet supported by this compiler.
   at Avalonia.Win32.Interop.UnmanagedMethods.GetMonitorInfo(IntPtr, UnmanagedMethods.MONITORINFO) + 0x23
   at Avalonia.Win32.ScreenImpl.<>c__DisplayClass4_0.<get_AllScreens>b__0(IntPtr, IntPtr, Rect&, IntPtr) + 0x82
   at Core2D.Avalonia!<BaseAddress>+0x1475a4b
```

# File Dialogs

Do not work.

```
Unhandled Exception: System.Exception: Method '[Avalonia.Win32]Avalonia.Win32.Interop.UnmanagedMethods.CoCreateInstance(Guid&,native int,int32,Guid&,object&)' requires non-trivial marshalling that is not yet supported by this compiler.
   at Avalonia.Win32.Interop.UnmanagedMethods.CoCreateInstance(Guid&, IntPtr, Int32, Guid&, Object&) + 0x23
   at Avalonia.Win32.SystemDialogImpl.<>c__DisplayClass0_0.<ShowFileDialogAsync>b__0() + 0xb1
   at System.Threading.Tasks.Task`1.InnerInvoke() + 0x31
   at System.Threading.Tasks.Task.Execute() + 0x1b
--- End of stack trace from previous location where exception was thrown ---
   at System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw() + 0x1f
   at System.Runtime.CompilerServices.TaskAwaiter.HandleNonSuccessAndDebuggerNotification(Task) + 0x43
   at Core2D.Avalonia.Editor.AvaloniaProjectEditorPlatform.<OnOpen>d__2.MoveNext() + 0x263
--- End of stack trace from previous location where exception was thrown ---
   at System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw() + 0x1f
   at Avalonia.Threading.JobRunner.RunJobs(Nullable`1) + 0x72
   at Avalonia.Win32.Win32Platform.WndProc(IntPtr, UInt32, IntPtr, IntPtr) + 0x7a
   at Core2D.Avalonia!<BaseAddress>+0x147576f
```

# STA

```
Unhandled Exception: System.PlatformNotSupportedException: Operation is not supported on this platform.
   at Internal.Runtime.Augments.RuntimeThread.TrySetApartmentState(ApartmentState) + 0x1c
   at Core2D.Avalonia.Program.Main(String[]) + 0x34
   at Core2D.Avalonia!<BaseAddress>+0x14ebc56
```

Workaroud in Program.cs:
```C#
//#if NET461
//       [STAThread]
//#endif
        static void Main(string[] args)
        {
//#if !NET461
//            Thread.CurrentThread.TrySetApartmentState(ApartmentState.STA);
//#endif
```

or just use only `[STAThread]` attribute for `Main`.

### ParseTypeConverter

Using generic class `ParseTypeConverter<T>` causes exceptions when rd.xml for that T type is missing.

When STA issue is commented out by disabled STA the following errors is thrown:

```
'Avalonia.Markup.Xaml.Converters.ParseTypeConverter<Avalonia.Thickness>' is missing metadata. For more information, please visit http://go.microsoft.com/fwlink/?LinkID=392859
   at System.Reflection.Runtime.TypeInfos.RuntimeConstructedGenericTypeInfo.ConstructedGenericTypeTable.Factory(RuntimeConstructedGenericTypeInfo.UnificationKey) + 0x130
   at System.Collections.Concurrent.ConcurrentUnifierWKeyed`2.GetOrAdd(K) + 0x8c
   at System.Reflection.Runtime.TypeInfos.RuntimeConstructedGenericTypeInfo.GetRuntimeConstructedGenericTypeInfo(RuntimeTypeInfo, RuntimeTypeInfo[], RuntimeTypeHandle) + 0x48
   at Avalonia.Markup.Xaml.AvaloniaTypeConverters.GetTypeConverter(Type) + 0x168
   at Avalonia.Markup.Xaml.PortableXaml.AvaloniaTypeAttributeProvider.GetCustomAttributes(Type, Boolean) + 0x12b
   at Portable.Xaml.TypeExtensionMethods.GetCustomAttribute[T](ICustomAttributeProvider, Boolean) + 0x47
   at Portable.Xaml.XamlType.LookupTypeConverter() + 0x4a
   at Portable.Xaml.XamlType.get_TypeConverter() + 0x20
   at Avalonia.Markup.Xaml.Converters.SetterValueTypeConverter.ConvertSetterValue(ITypeDescriptorContext, XamlSchemaContext, CultureInfo, Setter, Object) + 0x6d
   at Avalonia.Markup.Xaml.PortableXaml.PropertyXamlMember.PropertyInvoker.SetValue(Object, Object) + 0x77
   at Portable.Xaml.XamlObjectWriterInternal.SetValue(XamlMember, Object, Object) + 0x4a
```

Add to rd.xml based on:
https://github.com/dotnet/corert/blob/master/samples/WebApi/rd.xml#L48
```XML
<Type Name="Microsoft.AspNetCore.Hosting.Internal.StartupLoader+ConfigureServicesDelegateBuilder`1[[System.Object,System.Private.CoreLib]]" Dynamic="Required All" />
```
```XML
        <!-- <Assembly Name="Avalonia.Markup.Xaml" Dynamic="Required All" /> -->
        <Assembly Name="Avalonia.Markup.Xaml" Dynamic="Required All">
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Thickness,Avalonia.Visuals]]" Dynamic="Required All" />
        </Assembly>
```
does not fix all the generic cases:
```
'Avalonia.Markup.Xaml.Converters.ParseTypeConverter<Avalonia.CornerRadius>' is missing metadata. For more information, please visit http://go.microsoft.com/fwlink/?LinkID=392859
```
this also does not work:
```XML
        <Assembly Name="Avalonia.Markup.Xaml" Dynamic="Required All">
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[System.Object,System.Private.CoreLib]]" Dynamic="Required All" />
        </Assembly>
```
we need to include all cases for `Avalonia.Markup.Xaml.Converters.ParseTypeConverter`

Workaroud - add this line here https://github.com/AvaloniaUI/Avalonia/blob/e4032eee580d77feb9a7617c58a0caba656512d4/src/Markup/Avalonia.Markup.Xaml/AvaloniaTypeConverters.cs#L68:
```C#
Console.WriteLine($"<Type Name=\"Avalonia.Collections.AvaloniaListConverter`1[[{type},{type.Assembly.GetName().Name}]]\" Dynamic=\"Required All\" />");
```

```XML
        <Assembly Name="Avalonia.Markup.Xaml" Dynamic="Required All">
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Thickness,Avalonia.Visuals]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.CornerRadius,Avalonia.Visuals]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Controls.Classes,Avalonia.Styling]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.RelativePoint,Avalonia.Visuals]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Media.Geometry,Avalonia.Visuals]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Rect,Avalonia.Visuals]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Input.Cursor,Avalonia.Input]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Media.FontFamily,Avalonia.Visuals]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Controls.ColumnDefinitions,Avalonia.Controls]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Controls.RowDefinitions,Avalonia.Controls]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Input.KeyGesture,Avalonia.Input]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Size,Avalonia.Visuals]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Controls.GridLength,Avalonia.Controls]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Media.SolidColorBrush,Avalonia.Visuals]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Point,Avalonia.Visuals]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Media.Color,Avalonia.Visuals]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.Media.PathGeometry,Avalonia.Visuals]]" Dynamic="Required All" />
            <Type Name="Avalonia.Markup.Xaml.Converters.ParseTypeConverter`1[[Avalonia.RelativeRect,Avalonia.Visuals]]" Dynamic="Required All" />
        </Assembly>
```

next issue is same as with ParseTypeConverter:

```
'Avalonia.Collections.AvaloniaListConverter<System.Double>' is missing metadata. For more information, please visit http://go.microsoft.com/fwlink/?LinkID=392859
```

```C#
Console.WriteLine($"<Type Name=\"Avalonia.Collections.AvaloniaListConverter`1[[{type.GetGenericTypeDefinition()},{type.GetGenericTypeDefinition().Assembly.GetName().Name}]]\" Dynamic=\"Required All\" />");
```

https://github.com/AvaloniaUI/Avalonia/blob/02d3b6fd7a1106ce1cf14aaa491f17aa01a733ed/src/Markup/Avalonia.Markup.Xaml/AvaloniaTypeConverters.cs#L58

```XML
        <Assembly Name="Avalonia.Base" Dynamic="Required All" >
            <Type Name="Avalonia.Collections.AvaloniaListConverter`1[[System.Double,System.Private.CoreLib]]" Dynamic="Required All" />
        </Assembly>
```

### Marshalling Data

```
EETypeRva:0x0373CCE8 is missing delegate marshalling data. To enable delegate marshalling data, add a MarshalDelegate directive to the application rd.xml file. For more information, please visit http://go.microsoft.com/fwlink/?LinkID=393965
   at Internal.Runtime.CompilerHelpers.RuntimeInteropData.GetDelegateMarshallingStub(RuntimeTypeHandle, Boolean) + 0x91
   at System.Runtime.InteropServices.PInvokeMarshal.AllocateThunk(Delegate) + 0x7b
   at System.Runtime.CompilerServices.ConditionalWeakTable`2.GetValueLocked(TKey, ConditionalWeakTable`2.CreateValueCallback) + 0x2f
   at System.Runtime.CompilerServices.ConditionalWeakTable`2.GetValue(TKey, ConditionalWeakTable`2.CreateValueCallback) + 0x3d
   at System.Runtime.InteropServices.PInvokeMarshal.GetFunctionPointerForDelegate(Delegate) + 0x83
   at System.Globalization.CalendarData.GetCalendars(String, Boolean, CalendarId[]) + 0xf4
   at System.Globalization.CultureData.get_CalendarIds() + 0x38
   at System.Globalization.DateTimeFormatInfo.set_Calendar(Calendar) + 0x94
   at System.Globalization.CultureInfo.get_DateTimeFormat() + 0x57
   at Avalonia.Controls.Calendar..cctor() + 0x17
   at System.Runtime.CompilerServices.ClassConstructorRunner.EnsureClassConstructorRun(StaticClassConstructionContext*) + 0xd8
```

Looks like issue:
* https://github.com/dotnet/corert/issues/6060
* https://github.com/dotnet/corert/pull/6067
* Using version `<PackageReference Include="Microsoft.DotNet.ILCompiler" Version="1.0.0-alpha-26630-01" />`

Fix: Using older version of CoreRT:

```
'Avalonia.Markup.Xaml.Converters.ParseTypeConverter<Avalonia.RelativeRect>' is missing metadata. For more information, please visit http://go.microsoft.com/fwlink/?LinkID=392859
   at System.Reflection.Runtime.TypeInfos.RuntimeConstructedGenericTypeInfo.ConstructedGenericTypeTable.Factory(RuntimeConstructedGenericTypeInfo.UnificationKey) + 0x130
   at System.Collections.Concurrent.ConcurrentUnifierWKeyed`2.GetOrAdd(K) + 0x8c
   at System.Reflection.Runtime.TypeInfos.RuntimeConstructedGenericTypeInfo.GetRuntimeConstructedGenericTypeInfo(RuntimeTypeInfo, RuntimeTypeInfo[], RuntimeTypeHandle) + 0x48
   at Avalonia.Markup.Xaml.AvaloniaTypeConverters.GetTypeConverter(Type) + 0x168
   at Avalonia.Markup.Xaml.PortableXaml.AvaloniaTypeAttributeProvider.GetCustomAttributes(Type, Boolean) + 0x12b
   at Portable.Xaml.TypeExtensionMethods.GetCustomAttribute[T](ICustomAttributeProvider, Boolean) + 0x47
   at Portable.Xaml.XamlType.LookupTypeConverter() + 0x4a
   at Portable.Xaml.XamlType.get_TypeConverter() + 0x20
   at Portable.Xaml.XamlType.CanConvertFrom(XamlType) + 0x2f
   at Portable.Xaml.XamlMember.LookupRequiresChildNode() + 0x64
   at Portable.Xaml.XamlMember.get_RequiresChildNode() + 0x73
   at Portable.Xaml.TypeExtensionMethods.CompareMembers(XamlMember, XamlMember) + 0xf9
   at System.Collections.Generic.ArraySortHelper`1.InsertionSort(T[], Int32, Int32, Comparison`1) + 0x99
   at System.Collections.Generic.ArraySortHelper`1.IntrospectiveSort(T[], Int32, Int32, Comparison`1) + 0x5c
   at System.Collections.Generic.ArraySortHelper`1.Sort(T[], Int32, Int32, IComparer`1) + 0x74
```
