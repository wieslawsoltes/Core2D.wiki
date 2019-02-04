* https://dotnet.microsoft.com/download/dotnet-core/3.0
* https://github.com/dotnet/corert
* https://dotnet.myget.org/feed/dotnet-core/package/nuget/Microsoft.DotNet.ILCompiler

# Publish

### Windows
```
dotnet publish .\src\Core2D.UI.Avalonia\Core2D.UI.Avalonia.csproj -r win-x64 -c Release -f netcoreapp3.0 -p:CoreRT=True
```

### Linux
```
sudo apt-get install clang-3.9
```
```
dotnet publish ./src/Core2D.UI.Avalonia/Core2D.UI.Avalonia.csproj -r linux-x64 -c Release -f netcoreapp3.0 -p:CoreRT=True
```

### macOS
```
dotnet publish ./src/Core2D.UI.Avalonia/Core2D.UI.Avalonia.csproj -r osx-x64 -c Release -f netcoreapp3.0 -p:CoreRT=True
```

# Run

### Windows
```
.\src\Core2D.UI.Avalonia\bin\AnyCPU\Release\netcoreapp3.0\win-x64\native\Core2D.UI.Avalonia.exe
```

### Linux
```
./src/Core2D.UI.Avalonia/bin/AnyCPU/Release/netcoreapp3.0/linux-x64/native/Core2D.UI.Avalonia
```

### macOS
```
./src/Core2D.UI.Avalonia/bin/AnyCPU/Release/netcoreapp3.0/osx-x64/native/Core2D.UI.Avalonia
```

# SkiaSharp
1.68.0\
Copy to publish directory:
```
copy c:\Users\%USERNAME%\.nuget\packages\skiasharp\1.68.0\runtimes\win-x64\native\libSkiaSharp.dll src\Core2D.UI.Avalonia\bin\AnyCPU\Release\netcoreapp3.0\win-x64\native
```
```
copy c:\Users\$env:UserName\.nuget\packages\skiasharp\1.68.0\runtimes\win-x64\native\libSkiaSharp.dll src\Core2D.UI.Avalonia\bin\AnyCPU\Release\netcoreapp3.0\win-x64\native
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
# About Window

```
Unhandled Exception: System.Reflection.TargetInvocationException: Exception has been thrown by the target of an invocation. ---> System.Reflection.Tar
getInvocationException: Exception has been thrown by the target of an invocation. ---> EETypeRva:0x01C1FA50(System.Reflection.MissingRuntimeArtifactEx
ception): This object cannot be invoked because it was metadata-enabled for browsing only: 'System.Action<System.Object,System.EventArgs>.Invoke(Syste
m.Object,System.EventArgs)' For more information, please visit  http://go.microsoft.com/fwlink/?LinkID=616867
   at Internal.Reflection.Core.Execution.ExecutionEnvironment.GetMethodInvoker(RuntimeTypeInfo, QMethodDefinition, RuntimeTypeInfo[], MemberInfo) + 0x
133
   at System.Reflection.Runtime.MethodInfos.NativeFormat.NativeFormatMethodCommon.GetUncachedMethodInvoker(RuntimeTypeInfo[], MemberInfo) + 0x4f
   at System.Reflection.Runtime.MethodInfos.RuntimeMethodInfo.get_MethodInvoker() + 0xa7
   at System.Reflection.Runtime.MethodInfos.RuntimeMethodInfo.CreateDelegateNoThrowOnBindFailure(RuntimeTypeInfo, Object, Boolean) + 0x334
   at System.Reflection.Runtime.General.ReflectionCoreCallbacksImplementation.CreateDelegateWorker(Type, Object, MethodInfo, Boolean, Boolean) + 0x88
   at System.Reactive.ReflectionUtils.CreateDelegate[TDelegate](Object, MethodInfo) + 0x53
   at System.Reactive.Linq.ObservableImpl.FromEventPattern.Impl`2.GetHandler(Action`1) + 0xa9
   at System.Reactive.Linq.ObservableImpl.EventProducer`2.Session.Initialize() + 0x4f
   at System.Reactive.Linq.ObservableImpl.EventProducer`2.Session.Connect(IObserver`1) + 0x77
--- End of stack trace from previous location where exception was thrown ---
   at System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw() + 0x1f
   at System.Reactive.AnonymousSafeObserver`1.OnError(Exception) + 0x43
   at System.Reactive.Linq.ObservableImpl.Take`1.Count._.OnError(Exception) + 0x1b
   at System.Reactive.Linq.ObservableImpl.EventProducer`2.Session.Connect(IObserver`1) + 0xec
   at System.Reactive.Linq.ObservableImpl.EventProducer`2.Run(IObserver`1) + 0x70
   at System.Reactive.BasicProducer`1.SubscribeRaw(IObserver`1, Boolean) + 0xf1
   at System.Reactive.Producer`2.Run(IScheduler, Producer`2.State) + 0x11
   at System.Reactive.Concurrency.ScheduledItem`2.InvokeCore() + 0x52
   at System.Reactive.Concurrency.CurrentThreadScheduler.Trampoline.Run(SchedulerQueue`1) + 0xa7
   at System.Reactive.Concurrency.CurrentThreadScheduler.Schedule[TState](TState, TimeSpan, Func`3) + 0x10c
   at System.Reactive.Concurrency.LocalScheduler.Schedule[TState](TState, Func`3) + 0x88
   at System.Reactive.Producer`2.SubscribeRaw(IObserver`1, Boolean) + 0x119
   at Avalonia.Controls.Window.ShowDialog[TResult]() + 0x28b
   at Core2D.UI.Avalonia.Editor.AvaloniaProjectEditorPlatform.OnAboutDialog() + 0x6d
   at Core2D.UI.Avalonia!<BaseAddress>+0xde03e0
   at System.InvokeUtils.CallDynamicInvokeMethod(Object, IntPtr, Object, IntPtr, IntPtr, Object, Object[], BinderBundle, Boolean, Boolean, Boolean) +
0x252

   --- End of inner exception stack trace ---
   at System.InvokeUtils.CallDynamicInvokeMethod(Object, IntPtr, Object, IntPtr, IntPtr, Object, Object[], BinderBundle, Boolean, Boolean, Boolean) +
0x3fb
   at System.Delegate.DynamicInvokeImpl(Object[]) + 0xc8
   at Avalonia.Data.Converters.AlwaysEnabledDelegateCommand.Execute(Object) + 0x36
   at Avalonia.Controls.MenuItem.OnClick(RoutedEventArgs) + 0x6b
   at Core2D.UI.Avalonia!<BaseAddress>+0xcaaf66
   at System.InvokeUtils.CallDynamicInvokeMethod(Object, IntPtr, Object, IntPtr, IntPtr, Object, Object[], BinderBundle, Boolean, Boolean, Boolean) +
0x206
--- End of stack trace from previous location where exception was thrown ---
   at System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw() + 0x1f
   at Avalonia.Interactivity.RoutedEvent.<>c__DisplayClass25_0.<AddClassHandler>b__0(Tuple`2) + 0xea
   at Avalonia.Interactivity.Interactive.RaiseEventImpl(RoutedEventArgs) + 0x66
   at Avalonia.Interactivity.Interactive.BubbleEvent(RoutedEventArgs) + 0x9c
   at Avalonia.Interactivity.Interactive.RaiseEvent(RoutedEventArgs) + 0xb7
   at Avalonia.Controls.Platform.DefaultMenuInteractionHandler.PointerReleased(Object, PointerReleasedEventArgs) + 0x53
   at Core2D.UI.Avalonia!<BaseAddress>+0xcaaf66
   at System.InvokeUtils.CallDynamicInvokeMethod(Object, IntPtr, Object, IntPtr, IntPtr, Object, Object[], BinderBundle, Boolean, Boolean, Boolean) +
0x206

   --- End of inner exception stack trace ---
   at System.InvokeUtils.CallDynamicInvokeMethod(Object, IntPtr, Object, IntPtr, IntPtr, Object, Object[], BinderBundle, Boolean, Boolean, Boolean) +
0x3fb
   at System.Delegate.DynamicInvokeImpl(Object[]) + 0xc8
   at Avalonia.Interactivity.Interactive.RaiseEventImpl(RoutedEventArgs) + 0x12e
   at Avalonia.Interactivity.Interactive.BubbleEvent(RoutedEventArgs) + 0x9c
   at Avalonia.Interactivity.Interactive.RaiseEvent(RoutedEventArgs) + 0xb7
   at Avalonia.Input.MouseDevice.MouseUp(IMouseDevice, IInputRoot, Point, MouseButton, InputModifiers) + 0x122
   at Avalonia.Input.MouseDevice.ProcessRawEvent(RawMouseEventArgs) + 0x1e8
   at Avalonia.Input.InputManager.ProcessInput(RawInputEventArgs) + 0x40
   at Avalonia.Win32.WindowImpl.WndProc(IntPtr, UInt32, IntPtr, IntPtr) + 0x13a4
   at Core2D.UI.Avalonia!<BaseAddress>+0xb0a7ab
```

# ParseTypeConverter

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
