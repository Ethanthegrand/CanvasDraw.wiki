> [!WARNING]
> ### THIS PAGE IS INCOMPLETE AND A WORK-IN-PROGRESS
> Use the pages search on the right to access what part of the API you're after

---

> [!NOTE] 
> Welcome! This is the full detailed CanvasDraw API overview and documentation.\
> Click on any of the functions, properties or methods to view them in more depth.\
> Last updated on 25/11/2026 for CanvasDraw v4.22.0

## Table of Contents:
### [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation/#canvasdraw-1)
* [Constructors](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation/#constructors)
* [Properties](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation/#properties)
* [Functions](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation/#functions)

### [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation/#canvas-1)
* [Properties](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation/#properties-1)
* [Methods](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation/#methods)
* [Events](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation/#events)

> # API List

## CanvasDraw
*The main object for constructing canvases and managing image data.*\
*This object is created and initiated from requiring the module `require(CanvasDraw)`.*

> ### ***Properties***

* [**BlendingModes** : table](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.BlendingModes)

* [**Fonts** : table](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.Fonts)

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
*The main object for drawing and rendering.*\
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

> ### ***Methods***

* [**SetBuffer** (PixelBuffer, X?, Y? BufferWidth? BufferHeight?) : Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:SetBuffer())

> ### ***Events***

* [**OnRendered** (DeltaTime) : RBXScriptSignal](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.OnRendered)

* [**Updated** (DeltaTime) : RBXScriptSignal](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.Updated) ***`DEPRECATED`***
