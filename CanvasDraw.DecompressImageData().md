> # [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvasdraw) / DecompressImageData


```lua
CanvasDraw.DecompressImageData(
    CompressedImageData: CompressedImageData
) : ImageData
```
* Decompresses a `CompressedImageData` object and converts it back into an [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) object.
* Supports both the current Zstandard (Zstd) compression format and older JSON-encoded compression formats for backwards compatibility.
* Useful for retrieving previously compressed images, such as images stored in Datastores.

* **NOTE:** An unsupported compression format version will cause a warning to be issued and `nil` to be returned.

# Parameters

### CompressedImageData: `CompressedImageData`
* The compressed image data object to decompress.

# Returns

[`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
* The decompressed image, returned as an `ImageData` object.
* Returns `nil` if the compression format version is unsupported.

# Code Samples

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CanvasDraw = require(ReplicatedStorage:WaitForChild("CanvasDraw"))

-- Retrieve previously stored compressed image data
local CompressedImage = -- Your stored CompressedImageData object

-- Decompress the image
local ImageData = CanvasDraw.DecompressImageData(CompressedImage)

if ImageData then
    -- Create a canvas using the loaded image
    local Canvas = CanvasDraw.new(script.Parent, ImageData.ImageResolution)

    -- Render the decompressed image
    Canvas:SetBufferFromImage(ImageData)
end
```