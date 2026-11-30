> # [ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) / Clone

```lua
ImageData:Clone(): ImageData
```

* Creates and returns a new [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Documentation-%E2%80%90-ImageData) object containing a copy of the original image's pixel data.
* The cloned object has its own independent pixel buffer, so modifying either object does not affect the other.
* The clone retains the original image's resolution.

# Parameters

* None.

# Returns

[`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Documentation-%E2%80%90-ImageData)
* A new `ImageData` object containing a copy of the original image.

# Code Samples

```lua
-- Create an independent copy of the image.
local ClonedImage = ImageData:Clone()

-- Modify the clone without affecting the original.
ClonedImage:SetRGBA(0, 0, 1, 0, 0, 1)
```