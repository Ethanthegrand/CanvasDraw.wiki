The full detailed CanvasDraw API overview and documentation.
Click on any of the functions, properties or methods to view them in more depth

# CanvasDraw
*The main object and library for constructing and managing canvases and image data*\
*This object is created and initiated from requiring the module `require(CanvasDraw)`*

> ## ***Functions***

[CanvasDraw.**new** (Parent?, Resolution?, CanvasColour?, Blur?) : Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.new())
* Constructs and returns a new canvas object.

[CanvasDraw.**GetImageData** (SaveObject, SlowLoad?) : ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.GetImageData())
* Reads the selected SaveObject's compressed data and returns an ImageData object.

[CanvasDraw.**GetImageDataFromContent** (ImageContent, MaxWidth?, MaxHeight?) : ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.GetImageDataFromContent())
* Loads an image asset from a Content object and returns an ImageData object.

[CanvasDraw.**GetImageDataFromTextureId** (TextureId, MaxWidth?, MaxHeight?) : ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.GetImageDataFromTextureId())
* Loads an image asset from a TextureId and returns an ImageData object.