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