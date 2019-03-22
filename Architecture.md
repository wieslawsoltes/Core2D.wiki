# Core

The core logic of the `Core2D` is contained in 3 main projects:
* [Model](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Model) - The main abstract model.
* [ViewModels](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.ViewModels) - The default concrete view model.
* [Editor](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Editor) - The project editor.

# Editor

The most important part of `Core2D` is the [Editor](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Editor) project and the [ProjectEditor](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/ProjectEditor.Impl.cs) class. The editoed project changes are observed using [ProjectObserver](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/ProjectObserver.cs) class.

# Dependencies

The other parts are composed by using [IoC](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.ServiceProvider.Autofac), for example for [Avalonia](https://github.com/wieslawsoltes/Core2D/blob/9a27b31f8f280155108797624ca253e7e795cdf2/src/Core2D.UI.Avalonia/Program.cs#L79-L85) and [WPF](https://github.com/wieslawsoltes/Core2D/blob/9a27b31f8f280155108797624ca253e7e795cdf2/src/Core2D.UI.Wpf/App.xaml.cs#L28-L36). The editor and other parts of application use `IServiceProvider` interface to retrieve specific implementation during runtime. 

The editor dependencies are defined as Autofac modules:
* [Avalonia](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.UI.Avalonia/Modules)
* [WPF](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.UI.Wpf/Modules)

# Rendering

The rendering is abstracted using [IShapeRenderer](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Renderer/IShapeRenderer.cs) interface. 

There are several rendering back-ends implemented:
* [Avalonia](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Renderer.Avalonia)
* [Dxf](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Renderer.Dxf)
* [PdfSharp](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Renderer.PdfSharp)
* [SkiaSharp](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Renderer.SkiaSharp)
* [WinForms](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Renderer.WinForms)
* [Wpf](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Renderer.Wpf)

The [IShapeRenderer](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Renderer/IShapeRenderer.cs) interface is used to render shapes in `GUI` or for exported files like `.pdf` or `.png`.