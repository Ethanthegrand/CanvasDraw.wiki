> [!NOTE] 
> **Welcome! This is the full official CanvasDraw API overview and documentation.**\
> **Click on any of the functions, properties or methods to view them in more detail.**\
> *Last updated on 26/11/2026 for CanvasDraw v4.22.0*

## Table of Contents:
* ### [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvasdraw)
  * [Properties](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#properties)
  * [Constructors](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#constructors)
  * [Functions](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#functions)
* ### [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas)
  * [Properties](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#properties-1)
  * [Drawing Methods](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#drawing-methods)
  * [Fetch Methods](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#fetch-methods)
  * [Other Methods](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#other-methods)
  * [Events](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#events)
* ### [ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
  * [Properties](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#properties-2)
  * [Methods](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#methods)

## CanvasDraw
*The main object for constructing canvases and managing image data.*\
*This object is created and initiated from requiring the module `require(CanvasDraw)`.*

> ### ***Properties***

* [**BlendingModes** : table](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.BlendingModes)

* [**Fonts** : table](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.Fonts)

* [**LineTypes** : table](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.LineTypes)

* [**Version** : string](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.Version)

> ### ***Constructors***

* [**new** (Parent?, Resolution?, CanvasColour?, Blur?) : Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.new())

* [**CreateBlankImageData** (Width, Height) : ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.CreateBlankImageData())

> ### ***Functions***

* [**GetImageData** (SaveObject, SlowLoad?) : ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.GetImageData())

* [**GetImageDataFromContent** (ImageContent, MaxWidth?, MaxHeight?) : ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.GetImageDataFromContent())

* [**GetImageDataFromTextureId** (TextureId, MaxWidth?, MaxHeight?) : ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.GetImageDataFromTextureId())

* [**CreateSaveObject** (ImageData) : Instance](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.CreateSaveObject()) **[PLUGIN / COMMAND BAR ONLY]**

* [**CompressImageData** (ImageData, CompressionLevel?) : CompressedImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.CompressImageData())

* [**DecompressImageData** (CompressedImageData) : ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.DecompressImageData())

* [**GetColourU32** (R, G, B, A) : number](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.GetColourU32())

* [**GetColourU32FromColor3** (R, G, B, A) : number](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.GetColourU32FromColor3())

* [**GetRGBAFromColourU32** (ColourU32) : number, number, number, number](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.GetColourU32())

## Canvas
*The main object for drawing and rendering. Stores it's own layer of pixel data in memory.*\
*This object is constructed from the `CanvasDraw.new()` function.*

> ### ***Properties***

* [**AutoRender** : boolean](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.AutoRender)

* [**AutoRenderFpsLimit** : number](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.AutoRenderFpsLimit)

* [**AlphaBlendingMode** : number](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.AlphaBlendingMode)

* [**OutputWarnings** : boolean](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.OutputWarnings)

* [**GridTransparency** : number](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.GridTransparency)

* [**Buffer** : buffer](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.Buffer)

* [**EditableImage** : EditableImage](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.EditableImage)

* [**CanvasColour** : Color3](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.CanvasColour)

* [**CurrentResX** : number](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.CurrentResX)

* [**CurrentResY** : number](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.CurrentResY)

> ### ***Drawing Methods***

* [**SetBuffer** (PixelBuffer, X?, Y? BufferWidth? BufferHeight?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:SetBuffer())

* [**Fill** (Colour, Alpha?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:Fill())

* [**FillRGBA** (R, G, B, A?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:FillRGBA())

* [**Clear** ()](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:Clear())

* [**FloodFill** (Point, Colour, Alpha?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:FloodFill())

* [**SetRGBA** (X, Y, R, G, B, A)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:SetRGBA())

* [**SetU32** (X, Y, ColourU32)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:SetU32())

* [~~**DrawPixel** (Point, Colour) : Vector2~~](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:DrawPixel()) ***`DEPRECATED`***

* [**DrawLine** (PointA, PointB, Colour, Alpha?, Thickness?, LineType?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:DrawLine())

* [**DrawCircle** (Point, Radius, Colour, Alpha?, Fill?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:DrawLine())

* [**DrawRectangle** (PointA, PointB, Colour, Alpha?, Fill?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:DrawRectangle())

* [**DrawTriangle** (PointA, PointB, PointC, Colour, Alpha?, Fill?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:DrawTriangle())

* [**DrawImage** (ImageData, Point?, Scale?, TransparencyBlending?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:DrawImage())

* [**SetBufferFromImage** (ImageData)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:SetBufferFromImage())

* [**DrawRotatedImage** (ImageData, Angle, Point?, PivotPoint?, Scale?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:DrawRotatedImage())

* [**DrawImageRect** (ImageData, Point, RectOffset, RectSize, Scale?, FlipX?, FlipY?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:DrawImageRect())

* [**DrawFastImageRect** (ImageData, Point, RectOffset, RectSize)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:DrawFastImageRect())

* [**DrawTexturedTriangle** (PointA, PointB, PointC, UV1, UV2, UV3, ImageData, Z1?, Z2?, Z3?, Brightness?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:DrawTexturedTriangle())

* [**DrawDistortedImage** (PointA, PointB, PointC, PointD, ImageData, PerspectiveCorrection?, Brightness?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:DrawDistortedImage())

* [**DrawText** (Text, Point, Colour, FontName?, Alignment?, Scale?, Wrap?, Spacing?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:DrawText())

> ### ***Fetch Methods***

* [**GetRGBA** (X, Y)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:GetRGBA())

* [**GetU32** (X, Y)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:GetU32())

* [~~**GetPixel** (Point) : Color3~~](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:GetPixel()) ***`DEPRECATED`***

* [~~**GetPixelXY** (X, Y) : Color3~~](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:GetPixelXY()) ***`DEPRECATED`***

* [~~**GetPixels** (PointA?, PointB?) : {Color3}~~](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:GetPixels()) ***`DEPRECATED`***

* [**GetCirclePoints** (Point, Radius, Fill?) : {vector}](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:GetCirclePoints())

* [**GetLinePoints** (PointA, PointB, Thickness, RoundedCaps?) : {vector}](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:GetLinePoints())

* [**GetRectanglePoints** (PointA, PointB, Fill?) : {vector}](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:GetRectanglePoints())

* [**GetTrianglePoints** (PointA, PointB, PointC, Fill?) : {vector}](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:GetTrianglePoints())

* [**GetBuffer** (X?, Y?, BufferWidth?, BufferHeight?) : buffer](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:GetBuffer())

* [**GetMousePoint** () : Vector2?](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:GetMousePoint()) **[CLIENT/PLUGIN ONLY]**

* [**ViewportToCanvasPoint** (ScreenPosition) : Vector2](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:ViewportToCanvasPoint()) **[CLIENT/PLUGIN ONLY]**

* [**MouseIsOnTop** () : boolean](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:MouseIsOnTop()) **[CLIENT/PLUGIN ONLY]**

* [**CreateImageDataFromCanvas** (PointA?, PointB?) : ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:CreateImageDataFromCanvas())

* [**CreateImageContent** () : Content](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:CreateImageContent())

> ### ***Other Methods***

* [**SetStretchToFit** (Enable?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:SetStretchToFit())

* [**SetClearRGBA** (R, G, B, A)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:SetClearRGBA())

* [**Resize** (NewResolution)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:Resize())

* [**SetBlur** (Enable?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:SetBlur())

* [**Render** ()](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:Render())

* [**Destroy** ()](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:Render())

> ### ***Events***

* [**OnRendered** (DeltaTime) : RBXScriptSignal](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.OnRendered)

* [~~**Updated** (DeltaTime) : RBXScriptSignal~~](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.Updated) ***`DEPRECATED`***

## ImageData
*An object which stores raw uncompressed pixel data of an image in memory, which can be read or used for drawing methods on the canvas.*\
*This object also contains other useful functionality to modify the data when needed.*\
*This object is constructed from CanvasDraw image get functions, such as `CanvasDraw.GetImageData()`.*

> ### ***Properties***

* [**ImageBuffer** : buffer](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData.ImageBuffer)

* [**ImageResolution** : Vector2](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData.ImageResolution)

* [**Width** : number](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData.Width)

* [**Height** : number](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData.Height)

> ### ***Methods***

* [**SetRGBA** (X, Y, R, G, B, A)](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData:SetRGBA())

* [**SetU32** (X, Y, ColourU32)](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData:SetU32())

* [**GetRGBA** (X, Y) : number, number, number, number](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData:GetRGBA())

* [**GetU32** (X, Y,) : number](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData:GetU32())

* [**Tint** (Colour, T)](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData:Tint())

* [**TintRGB** (R, G, B, T)](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData:TintRGB())

* [**SetBuffer** (PixelBuffer, X?, Y?, BufferWidth?, BufferHeight?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData:SetBuffer())

* [**GetBuffer** (X?, Y?, BufferWidth?, BufferHeight?) : buffer](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData:GetBuffer())

* [**CreateImageContent** () : Content](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData:CreateImageContent())

* [**Flip** (Vertical?)](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData:Flip())

* [**Clone** () : ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData:Clone())

* [**Destroy** ()](https://github.com/Ethanthegrand/CanvasDraw/wiki/ImageData:Destroy())
