* https://github.com/dotnet/corert
* https://dotnet.myget.org/feed/dotnet-core/package/nuget/Microsoft.DotNet.ILCompiler

# Publish

```
dotnet publish .\src\Core2D.Avalonia\Core2D.Avalonia.csproj -r win-x64 -c Release -f netcoreapp2.1 -p:CoreRT=True
```

# Run

```
.\src\Core2D.Avalonia\bin\AnyCPU\Release\netcoreapp2.1\win-x64\publish\Core2D.Avalonia.exe
```

# SkiaSharp

Copy to publish directory:
```
c:\Users\<USERNAME>\.nuget\packages\skiasharp\1.60.0\runtimes\win7-x64\native\libSkiaSharp.dll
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

# Status

### STA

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

### ParseTypeConverter<T>

When STA issue is commented out by disabled STA the following errors is thrown:
```
Exception has been thrown by the target of an invocation.
   at System.InvokeUtils.CallDynamicInvokeMethod(Object, IntPtr, Object, IntPtr, IntPtr, Object, Object[], BinderBundle, Boolean, Boolean, Boolean) + 0x3c0
   at Internal.Reflection.Execution.MethodInvokers.VirtualMethodInvoker.Invoke(Object, Object[], BinderBundle, Boolean) + 0x8a
   at Internal.Reflection.Core.Execution.MethodInvoker.Invoke(Object, Object[], Binder, BindingFlags, CultureInfo) + 0x45
   at System.Reflection.Runtime.MethodInfos.RuntimeMethodInfo.Invoke(Object, BindingFlags, Binder, Object[], CultureInfo) + 0x5d
   at Portable.Xaml.Schema.XamlTypeInvoker.<>c__DisplayClass18_0.<CreateAddDelegate>b__0(Object, Object) + 0x4c
   at Portable.Xaml.Schema.XamlTypeInvoker.AddToCollection(Object, Object) + 0x141
   at Portable.Xaml.XamlObjectWriterInternal.AddToCollectionIfAppropriate(XamlType, XamlMember, Object, Object, Object) + 0xf0
   at Portable.Xaml.XamlObjectWriterInternal.StoreAppropriatelyTypedValue(XamlWriterInternalBase.ObjectState, XamlWriterInternalBase.MemberAndValue, Object, Object) + 0x1c5
   at Portable.Xaml.XamlObjectWriterInternal.OnWriteEndObject() + 0x2be
   at Portable.Xaml.XamlWriterInternalBase.WriteEndObject() + 0x39
   at Portable.Xaml.XamlServices.Transform(XamlReader, XamlWriter, Boolean) + 0x4e
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.LoadFromReader(XamlReader, AvaloniaXamlContext, IAmbientProvider) + 0x3a
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Stream, Assembly, Object, Uri) + 0x97
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Type, Object) + 0x170
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Object) + 0x5d
   at Avalonia.Controls.AppBuilderBase`1.Setup() + 0xe4
   at Core2D.Avalonia.Program.Main(String[]) + 0x2d9

Error loading xaml at resm:Avalonia.Themes.Default.DefaultTheme.xaml?assembly=Avalonia.Themes.Default: Error loading xaml at resm:Avalonia.Themes.Default.ToolTip.xaml?assembly=Avalonia.Themes.Default: Set value of
member '{clr-namespace:Avalonia.Styling;assembly=Avalonia.Styling}Setter.Value' threw an exception
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Uri, Uri, Object) + 0x171
   at Avalonia.Markup.Xaml.Styling.StyleInclude.get_Loaded() + 0x3b
   at Avalonia.Markup.Xaml.Styling.StyleInclude.Avalonia.Styling.ISetStyleParent.NotifyResourcesChanged(ResourcesChangedEventArgs) + 0xc
   at Avalonia.Styling.Styles.<.ctor>b__2_0(IStyle) + 0x62
   at Avalonia.Collections.AvaloniaListExtensions.<>c__DisplayClass1_0`1.<ForEachItem>g__Add|0(Int32, IList) + 0x92
   at Avalonia.Collections.AvaloniaList`1.NotifyAdd(IList, Int32) + 0x51
   at Core2D.Avalonia!<BaseAddress>+0x164f4a0
   at System.InvokeUtils.CallDynamicInvokeMethod(Object, IntPtr, Object, IntPtr, IntPtr, Object, Object[], BinderBundle, Boolean, Boolean, Boolean) + 0x1dc

Error loading xaml at resm:Avalonia.Themes.Default.ToolTip.xaml?assembly=Avalonia.Themes.Default: Set value of member '{clr-namespace:Avalonia.Styling;assembly=Avalonia.Styling}Setter.Value' threw an exception
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Uri, Uri, Object) + 0x171
   at Avalonia.Markup.Xaml.Styling.StyleInclude.get_Loaded() + 0x3b
   at Avalonia.Markup.Xaml.Styling.StyleInclude.Avalonia.Styling.ISetStyleParent.NotifyResourcesChanged(ResourcesChangedEventArgs) + 0xc
   at Avalonia.Styling.Styles.<.ctor>b__2_0(IStyle) + 0x62
   at Avalonia.Collections.AvaloniaListExtensions.<>c__DisplayClass1_0`1.<ForEachItem>g__Add|0(Int32, IList) + 0x92
   at Avalonia.Collections.AvaloniaList`1.NotifyAdd(IList, Int32) + 0x51
   at Core2D.Avalonia!<BaseAddress>+0x164f4a0
   at System.InvokeUtils.CallDynamicInvokeMethod(Object, IntPtr, Object, IntPtr, IntPtr, Object, Object[], BinderBundle, Boolean, Boolean, Boolean) + 0x1dc
--- End of stack trace from previous location where exception was thrown ---
   at System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw() + 0x1f
   at System.Linq.Expressions.Interpreter.MethodInfoCallInstruction.Run(InterpretedFrame) + 0x1d2
   at System.Linq.Expressions.Interpreter.Interpreter.Run(InterpretedFrame) + 0x2d
   at System.Linq.Expressions.Interpreter.LightLambda.RunVoid(Object[]) + 0x7a
   at Core2D.Avalonia!<BaseAddress>+0x1114380
   at Portable.Xaml.MemberExpressionExtensions.<>c__DisplayClass8_0.<BuildCallExpression>b__0(Object, Object) + 0xa3
   at Portable.Xaml.Schema.XamlTypeInvoker.AddToCollection(Object, Object) + 0xd6
   at Portable.Xaml.XamlObjectWriterInternal.AddToCollectionIfAppropriate(XamlType, XamlMember, Object, Object, Object) + 0xf0
   at Portable.Xaml.XamlObjectWriterInternal.StoreAppropriatelyTypedValue(XamlWriterInternalBase.ObjectState, XamlWriterInternalBase.MemberAndValue, Object, Object) + 0x1c5
   at Portable.Xaml.XamlObjectWriterInternal.OnWriteEndObject() + 0x2be
   at Portable.Xaml.XamlWriterInternalBase.WriteEndObject() + 0x39
   at Portable.Xaml.XamlServices.Transform(XamlReader, XamlWriter, Boolean) + 0x4e
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.LoadFromReader(XamlReader, AvaloniaXamlContext, IAmbientProvider) + 0x3a
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Stream, Assembly, Object, Uri) + 0x97
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Uri, Uri, Object) + 0x9f

Set value of member '{clr-namespace:Avalonia.Styling;assembly=Avalonia.Styling}Setter.Value' threw an exception
   at Portable.Xaml.XamlObjectWriterInternal.SetValue(XamlMember, Object, Object) + 0x8b
   at Portable.Xaml.XamlObjectWriterInternal.SetValue(XamlMember, Object) + 0xc5
   at Portable.Xaml.XamlObjectWriterInternal.OnWriteEndMember() + 0x307
   at Portable.Xaml.XamlWriterInternalBase.WriteEndMember() + 0x2a
   at Portable.Xaml.XamlServices.Transform(XamlReader, XamlWriter, Boolean) + 0x4e
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.LoadFromReader(XamlReader, AvaloniaXamlContext, IAmbientProvider) + 0x3a
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Stream, Assembly, Object, Uri) + 0x97
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Uri, Uri, Object) + 0x9f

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

trying to add to rd.xml based on:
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
        </Assembly>
```

next issue:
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

more:
```
Exception has been thrown by the target of an invocation.
   at System.InvokeUtils.CallDynamicInvokeMethod(Object, IntPtr, Object, IntPtr, IntPtr, Object, Object[], BinderBundle, Boolean, Boolean, Boolean) + 0x3c0
   at Internal.Reflection.Execution.MethodInvokers.VirtualMethodInvoker.Invoke(Object, Object[], BinderBundle, Boolean) + 0x8a
   at Internal.Reflection.Core.Execution.MethodInvoker.Invoke(Object, Object[], Binder, BindingFlags, CultureInfo) + 0x45
   at System.Reflection.Runtime.MethodInfos.RuntimeMethodInfo.Invoke(Object, BindingFlags, Binder, Object[], CultureInfo) + 0x5d
   at Portable.Xaml.Schema.XamlTypeInvoker.<>c__DisplayClass18_0.<CreateAddDelegate>b__0(Object, Object) + 0x4c
   at Portable.Xaml.Schema.XamlTypeInvoker.AddToCollection(Object, Object) + 0x141
   at Portable.Xaml.XamlObjectWriterInternal.AddToCollectionIfAppropriate(XamlType, XamlMember, Object, Object, Object) + 0xf0
   at Portable.Xaml.XamlObjectWriterInternal.StoreAppropriatelyTypedValue(XamlWriterInternalBase.ObjectState, XamlWriterInternalBase.MemberAndValue, Object, Object) + 0x1c5
   at Portable.Xaml.XamlObjectWriterInternal.OnWriteEndObject() + 0x2be
   at Portable.Xaml.XamlWriterInternalBase.WriteEndObject() + 0x39
   at Portable.Xaml.XamlServices.Transform(XamlReader, XamlWriter, Boolean) + 0x4e
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.LoadFromReader(XamlReader, AvaloniaXamlContext, IAmbientProvider) + 0x3a
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Stream, Assembly, Object, Uri) + 0x97
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Type, Object) + 0x170
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Object) + 0x5d
   at Avalonia.Controls.AppBuilderBase`1.Setup() + 0xe4
   at Core2D.Avalonia.Program.Main(String[]) + 0x2d9

Error loading xaml at resm:Avalonia.Themes.Default.DefaultTheme.xaml?assembly=Avalonia.Themes.Default: Error loading xaml at resm:Avalonia.Themes.Default.CalendarItem.xaml?assembly=Avalonia.Themes.Default: Could not convert object 'Template' (of type System.String) to {clr-namespace:Avalonia;assembly=Avalonia.Base}AvaloniaProperty: A type initializer threw an exception. To determine which type, inspect the InnerException's StackTrace property.
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Uri, Uri, Object) + 0x171
   at Avalonia.Markup.Xaml.Styling.StyleInclude.get_Loaded() + 0x3b
   at Avalonia.Markup.Xaml.Styling.StyleInclude.Avalonia.Styling.ISetStyleParent.NotifyResourcesChanged(ResourcesChangedEventArgs) + 0xc
   at Avalonia.Styling.Styles.<.ctor>b__2_0(IStyle) + 0x62
   at Avalonia.Collections.AvaloniaListExtensions.<>c__DisplayClass1_0`1.<ForEachItem>g__Add|0(Int32, IList) + 0x92
   at Avalonia.Collections.AvaloniaList`1.NotifyAdd(IList, Int32) + 0x51
   at Core2D.Avalonia!<BaseAddress>+0x1653c08
   at System.InvokeUtils.CallDynamicInvokeMethod(Object, IntPtr, Object, IntPtr, IntPtr, Object, Object[], BinderBundle, Boolean, Boolean, Boolean) + 0x1dc

Error loading xaml at resm:Avalonia.Themes.Default.CalendarItem.xaml?assembly=Avalonia.Themes.Default: Could not convert object 'Template' (of type System.String) to {clr-namespace:Avalonia;assembly=Avalonia.Base}AvaloniaProperty: A type initializer threw an exception. To determine which type, inspect the InnerException's StackTrace property.
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Uri, Uri, Object) + 0x171
   at Avalonia.Markup.Xaml.Styling.StyleInclude.get_Loaded() + 0x3b
   at Avalonia.Markup.Xaml.Styling.StyleInclude.Avalonia.Styling.ISetStyleParent.NotifyResourcesChanged(ResourcesChangedEventArgs) + 0xc
   at Avalonia.Styling.Styles.<.ctor>b__2_0(IStyle) + 0x62
   at Avalonia.Collections.AvaloniaListExtensions.<>c__DisplayClass1_0`1.<ForEachItem>g__Add|0(Int32, IList) + 0x92
   at Avalonia.Collections.AvaloniaList`1.NotifyAdd(IList, Int32) + 0x51
   at Core2D.Avalonia!<BaseAddress>+0x1653c08
   at System.InvokeUtils.CallDynamicInvokeMethod(Object, IntPtr, Object, IntPtr, IntPtr, Object, Object[], BinderBundle, Boolean, Boolean, Boolean) + 0x1dc
--- End of stack trace from previous location where exception was thrown ---
   at System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw() + 0x1f
   at System.Linq.Expressions.Interpreter.MethodInfoCallInstruction.Run(InterpretedFrame) + 0x1d2
   at System.Linq.Expressions.Interpreter.Interpreter.Run(InterpretedFrame) + 0x2d
   at System.Linq.Expressions.Interpreter.LightLambda.RunVoid(Object[]) + 0x7a
   at Core2D.Avalonia!<BaseAddress>+0x1114380
   at Portable.Xaml.MemberExpressionExtensions.<>c__DisplayClass8_0.<BuildCallExpression>b__0(Object, Object) + 0xa3
   at Portable.Xaml.Schema.XamlTypeInvoker.AddToCollection(Object, Object) + 0xd6
   at Portable.Xaml.XamlObjectWriterInternal.AddToCollectionIfAppropriate(XamlType, XamlMember, Object, Object, Object) + 0xf0
   at Portable.Xaml.XamlObjectWriterInternal.StoreAppropriatelyTypedValue(XamlWriterInternalBase.ObjectState, XamlWriterInternalBase.MemberAndValue, Object, Object) + 0x1c5
   at Portable.Xaml.XamlObjectWriterInternal.OnWriteEndObject() + 0x2be
   at Portable.Xaml.XamlWriterInternalBase.WriteEndObject() + 0x39
   at Portable.Xaml.XamlServices.Transform(XamlReader, XamlWriter, Boolean) + 0x4e
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.LoadFromReader(XamlReader, AvaloniaXamlContext, IAmbientProvider) + 0x3a
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Stream, Assembly, Object, Uri) + 0x97
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Uri, Uri, Object) + 0x9f

Could not convert object 'Template' (of type System.String) to {clr-namespace:Avalonia;assembly=Avalonia.Base}AvaloniaProperty: A type initializer threw an exception. To determine which type, inspect the InnerException's StackTrace property.
   at Portable.Xaml.XamlObjectWriterInternal.GetCorrectlyTypedValue(XamlMember, XamlType, Object) + 0x3cf
   at Portable.Xaml.XamlObjectWriterInternal.StoreAppropriatelyTypedValue(XamlWriterInternalBase.ObjectState, XamlWriterInternalBase.MemberAndValue, Object, Object) + 0x1fa
   at Portable.Xaml.XamlObjectWriterInternal.OnWriteValue(Object) + 0x8a
   at Portable.Xaml.XamlServices.Transform(XamlReader, XamlWriter, Boolean) + 0x4e
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.LoadFromReader(XamlReader, AvaloniaXamlContext, IAmbientProvider) + 0x3a
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Stream, Assembly, Object, Uri) + 0x97
   at Avalonia.Markup.Xaml.AvaloniaXamlLoader.Load(Uri, Uri, Object) + 0x9f

A type initializer threw an exception. To determine which type, inspect the InnerException's StackTrace property.
   at System.Runtime.CompilerServices.ClassConstructorRunner.EnsureClassConstructorRun(StaticClassConstructionContext*) + 0x18c
   at System.Runtime.CompilerServices.RuntimeHelpers.RunClassConstructor(RuntimeTypeHandle) + 0x30
   at Avalonia.AvaloniaPropertyRegistry.GetRegistered(Type) + 0x96
   at Avalonia.AvaloniaPropertyRegistry.FindRegistered(Type, String) + 0x7e
   at Avalonia.Markup.Xaml.Converters.AvaloniaPropertyTypeConverter.ConvertFrom(ITypeDescriptorContext, CultureInfo, Object) + 0xc0
   at Portable.Xaml.XamlObjectWriterInternal.GetCorrectlyTypedValue(XamlMember, XamlType, Object) + 0x281

A type initializer threw an exception. To determine which type, inspect the InnerException's StackTrace property.
   at System.Runtime.CompilerServices.ClassConstructorRunner.EnsureClassConstructorRun(StaticClassConstructionContext*) + 0x18c
   at System.Runtime.CompilerServices.ClassConstructorRunner.CheckStaticClassConstructionReturnGCStaticBase(StaticClassConstructionContext*, Object) + 0xc
   at Avalonia.Controls.Primitives.CalendarItem..cctor() + 0x24
   at System.Runtime.CompilerServices.ClassConstructorRunner.EnsureClassConstructorRun(StaticClassConstructionContext*) + 0xd8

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

Using older version of CoreRT:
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
