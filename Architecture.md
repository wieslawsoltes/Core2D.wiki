# 1. Introduction

The main `Core2D` logic is implemented in the following projects:

1. [Base](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Model) - The common base classes.
2. [Model](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Model) - The main object model.
3. [Model Extensions](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Model.Extensions) - The main model extensions and helpers.
4. [ViewModels](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.ViewModels) - The default concrete view model.
5. [Editor](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Editor) - The project editor.

# 2. Implementation

## 2.1. Base

- [Observable Object](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Base/IObservableObject.cs)
- [Default Observable Object](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.ViewModels/ObservableObject.cs) - The observable object base class.
- [Copyable](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Base/ICopyable.cs)

## 2.2. Model

- [Connectable](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/IConnectable.cs)
- [Drawable](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/IDrawable.cs)
- [Selectable](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/ISelectable.cs)
- [Selection](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/ISelection.cs)

### 2.2.1. Containers

- [Base Container](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Containers/IBaseContainer.cs)
  - [Project Container](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Containers/IProjectContainer.cs)
  - [Document Container](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Containers/IDocumentContainer.cs)
  - [Page Container](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Containers/IPageContainer.cs)
  - [Layer Container](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Containers/ILayerContainer.cs)

The [Layer Container](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Containers/ILayerContainer.cs) contains rendered [shapes](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Shapes/IBaseShape.cs).

### 2.2.2. Data

- [Bindable](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Data/IBindable.cs)
- [Data Flow](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Data/IDataFlow.cs)
- [Context](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Data/IContext.cs)
- [Property](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Data/IProperty.cs)
- [Database](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Data/IDatabase.cs)
- [Column](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Data/IColumn.cs)
- [Record](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Data/IRecord.cs)
- [Value](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Data/IValue.cs)

### 2.2.3. History

- [History](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/History/IHistory.cs)

### 2.2.4. Interfaces

- [Container Factory](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Interfaces/IContainerFactory.cs)
- [Factory](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Interfaces/IFactory.cs)
- [File System](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Interfaces/IFileSystem.cs)
  - [FileSystem.DotNet](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.FileSystem.DotNet)- The .NET file system.
- [File Writer](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Interfaces/IFileWriter.cs)
  - [FileWriter.Dxf](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.FileWriter.Dxf)- The dxf file writer.
  - [FileWriter.Emf](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.FileWriter.Emf)- The emf file writer.
  - [FileWriter.PdfSharp](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.FileWriter.PdfSharp) - The pdf file writer.
  - [FileWriter.SkiaSharp](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.FileWriter.SkiaSharp) - The SkiaSharp file writers.
    - [BmpSkiaSharpWriter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.FileWriter.SkiaSharp/BmpSkiaSharpWriter.cs) - The bmp file writer.
    - [GifSkiaSharpWriter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.FileWriter.SkiaSharp/GifSkiaSharpWriter.cs) - The gif file writer.
    - [IcoSkiaSharpWriter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.FileWriter.SkiaSharp/IcoSkiaSharpWriter.cs) - The ico file writer.
    - [JpegSkiaSharpWriter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.FileWriter.SkiaSharp/JpegSkiaSharpWriter.cs) - The jpeg file writer.
    - [KtxSkiaSharpWriter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.FileWriter.SkiaSharp/KtxSkiaSharpWriter.cs) - The ktx file writer.
    - [PdfSkiaSharpWriter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.FileWriter.SkiaSharp/PdfSkiaSharpWriter.cs) - The pdf file writer.
    - [PngSkiaSharpWriter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.FileWriter.SkiaSharp/PngSkiaSharpWriter.cs) - The png file writer.
    - [SvgSkiaSharpWriter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.FileWriter.SkiaSharp/SvgSkiaSharpWriter.cs) - The svg file writer.
    - [WbmpSkiaSharpWriter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.FileWriter.SkiaSharp/WbmpSkiaSharpWriter.cs) - The wbmp file writer.
    - [WebpSkiaSharpWriter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.FileWriter.SkiaSharp/WebpSkiaSharpWriter.cs) - The webp file writer.
- [Image Importer](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Interfaces/IImageImporter.cs)
- [Json Serializer](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Interfaces/IJsonSerializer.cs)
  - [Serializer.Newtonsoft](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Serializer.Newtonsoft) - The json serializer.
- [Log](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Interfaces/ILog.cs)
  - [Log.Trace](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Log.Trace) - The trace logger.
- [Project Exporter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Interfaces/IProjectExporter.cs)
- [Script Runner](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Interfaces/IScriptRunner.cs)
  - [ScriptRunner.Roslyn](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.ScriptRunner.Roslyn) - The C# scripting.
- [Shape Factory](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Interfaces/IShapeFactory.cs)
- [Text Clipboard](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Interfaces/ITextClipboard.cs)
- [Text Field Reader](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Interfaces/ITextFieldReader.cs)
  - [TextFieldReader.CsvHelper](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.TextFieldReader.CsvHelper) - The csv file reader.
- [Text Field Writer](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Interfaces/ITextFieldWriter.cs)
  - [TextFieldWriter.CsvHelper](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.TextFieldWriter.CsvHelper) - The csv file writer.
- [Xaml Serializer](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Interfaces/IXamlSerializer.cs)
  - [Serializer.Xaml](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Serializer.Xaml) - The xaml serializer.

### 2.2.5. Renderer

The rendering subsystem is abstracted using [IShapeRenderer](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Renderer/IShapeRenderer.cs) interface. 

The [IShapeRenderer](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Renderer/IShapeRenderer.cs) interface is used to render shapes in `GUI` or for exported files like `pdf`, `png` and many more. There are several rendering back-ends already implemented.

- [IShapeRenderer](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Renderer/IShapeRenderer.cs) 
  - [Avalonia](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Renderer.Avalonia)
  - [Dxf](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Renderer.Dxf)
  - [PdfSharp](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Renderer.PdfSharp)
  - [SkiaSharp](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Renderer.SkiaSharp)
  - [WinForms](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Renderer.WinForms)
  - [Wpf](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Renderer.Wpf)

When rendering shapes can be presented differently depending on current context by using [IContainerPresenter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Renderer/IContainerPresenter.cs). There are few built-in presenters used by editor and exporters.

- [Container Presenter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Renderer/IContainerPresenter.cs)
  - [Editor Presenter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Renderer/Presenters/EditorPresenter.cs)
  - [Export Presenter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Renderer/Presenters/ExportPresenter.cs)
  - [Template Presenter](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Renderer/Presenters/TemplatePresenter.cs)

The rendering subsystem is using several interface to control rendering state like data caching and state management.

- [Cache](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Renderer/ICache.cs)
- [ImageCache](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Renderer/IImageCache.cs)
- [Matrix Object](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Renderer/IMatrixObject.cs)
- [Shape Renderer State](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Renderer/IShapeRendererState.cs)
- [Shape State](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Renderer/IShapeState.cs)

### 2.2.6. Shapes

- [Shape](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Shapes/IBaseShape.cs)
  - [Point](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Shapes/IPointShape.cs)
  - [Path](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Shapes/IPathShape.cs)
  - [Line](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Shapes/ILineShape.cs)
  - [Text](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Shapes/ITextShape.cs)
    - [Image](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Shapes/IImageShape.cs)
    - [Ellipse](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Shapes/IEllipseShape.cs)
    - [Rectangle](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Shapes/IRectangleShape.cs)
  - [Connectable](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Shapes/IConnectableShape.cs)
    - [Group](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Shapes/IGroupShape.cs)
  - [Arc](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Shapes/IArcShape.cs)
  - [Quadratic Bezier](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Shapes/IQuadraticBezierShape.cs)
  - [Cubic Bezier](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Shapes/ICubicBezierShape.cs)

### 2.2.7. Path

- [Path Segment](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Path/IPathSegment.cs)
  - [Arc Segment](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Path/Segments/IArcSegment.cs)
  - [Cubic Bezier Segment](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Path/Segments/ICubicBezierSegment.cs)
  - [Line Segment](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Path/Segments/ILineSegment.cs)
  - [Quadratic Bezier Segment](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Path/Segments/IQuadraticBezierSegment.cs)
  - [Path Poly Segment](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Path/IPathPolySegment.cs)
    - [Poly Cubic Bezier Segment](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Path/Segments/IPolyCubicBezierSegment.cs)
    - [Poly Line Segment](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Path/Segments/IPolyLineSegment.cs)
    - [Poly Quadratic Bezier Segment](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Path/Segments/IPolyQuadraticBezierSegment.cs)

- [Path Figure](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Path/IPathFigure.cs)
- [Path Geometry](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Path/IPathGeometry.cs)
- [Geometry Context](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Path/IGeometryContext.cs)

### 2.2.8. Style

The style is used by `Renderer` to draw shapes and text. Each shape can have its own style or multiple shapes can share same style as reference. The styles are generally cached by renderer whenever possible and invalidated by project observer.

- [Color](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Style/IColor.cs)
  - [Argb Color](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Style/IArgbColor.cs)
- [Base Style](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Style/IBaseStyle.cs)
  - [Shape Style](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Style/IShapeStyle.cs)
  - [Arrow Style](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Style/IArrowStyle.cs)
- [Line Style](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Style/ILineStyle.cs)
- [Text Style](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Style/ITextStyle.cs)
- [Font Style](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Model/Style/IFontStyle.cs)

## 2.3. Model Extensions

The [model extensions](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Model.Extensions) object model extensions methods and helper classes.

## 2.4. ViewModels

The default concrete [view models](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.ViewModels) used by `Core2D`.

- [Factory](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.ViewModels/Factory.cs) - The default view model factory.

## 2.5. Editor

The core part of `Core2D` editor is the [Editor](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Editor) project.

### 2.5.1. Project Editor

The editing functionality is provided by [ProjectEditor](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/ProjectEditor.cs) class, the input is handled in [ProjectEditorInputTarget](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/ProjectEditorInputTarget.cs) class and changes are tracked by [ProjectObserver](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/ProjectObserver.cs) class.

### 2.5.2. Project Extensions

There are several [project extension methods](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/ProjectExtensions.cs) used by editor for common tasks.

### 2.5.3. Project Observer

The changes when editing projects are observed using [project observer](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/ProjectObserver.cs). depending on detected changes project observer can for example invalidate renderer caches or request canvas redraw operation.

### 2.5.4. Editor Interfaces

To enable editor support in your application you have to implement the following interfaces.
- [Editor Canvas Platform](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Interfaces/IEditorCanvasPlatform.cs)
- [Editor Layout Platform](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Interfaces/IEditorLayoutPlatform.cs)
- [Project Editor Platform](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Interfaces/IProjectEditorPlatform.cs)

### 2.5.5. Scripting

The editor supports C# scripting by using [Rolsyn C# scripting](https://github.com/dotnet/roslyn/wiki/Scripting-API-Samples). The script exposes the [Editor](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/EditorScript.cs#L14) object property. The C# script samples are available [here](https://github.com/wieslawsoltes/Core2D/tree/master/scripts).

### 2.5.6. Factories

The editor provides access to three default factories which also available from C# scripts (exposed via editor properties `Editor.Factory`, `Editor.ContainerFactory` and `Editor.ShapeFactory`).
- [Factory](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.ViewModels/Factory.cs)
- [Container Factory](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Factories/ContainerFactory.cs)
- [Shape Factory](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Factories/ShapeFactory.cs)

### 2.5.7. Bounds

The bounds and hit-testing support for editor. Used to calculate shape bounds and for shape hit testing.

- [HitTest](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Bounds/HitTest.cs) - The hit-test manager.
- [Bounds](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Bounds/IBounds.cs) - The bounds base class.
  - [Arc](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Bounds/Shapes/BoundsArc.cs)
  - [Cubic Bezier](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Bounds/Shapes/BoundsCubicBezier.cs)
  - [Ellipse](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Bounds/Shapes/BoundsEllipse.cs)
  - [Group](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Bounds/Shapes/BoundsGroup.cs)
  - [Image](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Bounds/Shapes/BoundsImage.cs)
  - [Line](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Bounds/Shapes/BoundsLine.cs)
  - [Path](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Bounds/Shapes/BoundsPath.cs)
  - [Point](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Bounds/Shapes/BoundsPoint.cs)
  - [Quadratic Bezier](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Bounds/Shapes/BoundsQuadraticBezier.cs)
  - [Rectangle](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Bounds/Shapes/BoundsRectangle.cs)
  - [Text](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Bounds/Shapes/BoundsText.cs)

### 2.5.8. Designer

The design time `DataContext` support for `xaml` previevers.

- [DesignerContext](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Designer/DesignerContext.cs)

### 2.5.9. History

The  default project editor undo/redo history manager.

- [StackHistory](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/History/StackHistory.cs) - Undo/redo stack based action history.

### 2.5.10. Input

The editor input system responsible for handling pointer and keyboard events.

- [Input Source](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Input/IInputSource.cs)
  - [Input Source](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Input/InputSource.cs)
- [Input Target](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Input/IInputTarget.cs)
- [Input Processor](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Input/InputProcessor.cs)

### 2.5.11. Recent

The recent files data model.

- [Recent File](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Recent/RecentFile.cs)
- [Recents](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Recent/Recents.cs)

### 2.5.12. Tools

The editor tools used to draw, select and edit shapes.

- [Tool](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Interfaces/ITool.cs)
  - [Editor Tool](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Interfaces/IEditorTool.cs)
    - [Arc](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/ToolArc.cs)
    - [Cubic Bezier](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/ToolCubicBezier.cs)
    - [Ellipse](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/ToolEllipse.cs)
    - [Image](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/ToolImage.cs)
    - [Line](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/ToolLine.cs)
    - [None](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/ToolNone.cs)
    - [Path](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/ToolPath.cs)
    - [Point](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/ToolPoint.cs)
    - [Quadratic Bezier](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/ToolQuadraticBezier.cs)
    - [Rectangle](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/ToolRectangle.cs)
    - [Selection](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/ToolSelection.cs)
    - [Text](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/ToolText.cs)
  - [Path Tool](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Interfaces/IPathTool.cs)
    - [Arc](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/Path/PathToolArc.cs)
    - [Cubic Bezier](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/Path/PathToolCubicBezier.cs)
    - [Line](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/Path/PathToolLine.cs)
    - [Move](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/Path/PathToolMove.cs)
    - [Quadratic Bezier](https://github.com/wieslawsoltes/Core2D/blob/master/src/Core2D.Editor/Tools/Path/PathToolQuadraticBezier.cs)

The tool settings are available separately for each [tool](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Editor/Tools/Settings) and [path tool](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Editor/Tools/Path/Settings).

For each tool there is custom [selection](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.Editor/Tools/Selection) implementation.

# 3. Dependencies

The `Core2D` dependencies are composed using [IoC container](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.ServiceProvider.Autofac) (e.g. [Avalonia](https://github.com/wieslawsoltes/Core2D/blob/9a27b31f8f280155108797624ca253e7e795cdf2/src/Core2D.UI.Avalonia/Program.cs#L79-L85) and [WPF](https://github.com/wieslawsoltes/Core2D/blob/9a27b31f8f280155108797624ca253e7e795cdf2/src/Core2D.UI.Wpf/App.xaml.cs#L28-L36)). The editor and other parts of application use `IServiceProvider` interface to retrieve specific implementation during runtime. The dependencies are specified as `Autofac` modules.

## 3.1. Avalonia

* [Avalonia](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.UI.Avalonia/Modules)

## 3.2. WPF

* [WPF](https://github.com/wieslawsoltes/Core2D/tree/master/src/Core2D.UI.Wpf/Modules)
