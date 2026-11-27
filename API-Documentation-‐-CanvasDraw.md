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

* [**GetRGBAFromColourU32** (ColourU32) : number, number, number, number](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.GetRGBAFromColourU32())