> # [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvasdraw) / CompressImageData


```lua
CanvasDraw.CompressImageData(
    ImageData: ImageData, CompressionLevel: number?
) : CompressedImageData
```
* Compresses an [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) object using Zstandard (Zstd) compression and returns a much smaller `CompressedImageData` object.
* The resulting object contains the compressed pixel data, original image dimensions, and compression settings.
* Particularly useful for storing image data in Roblox DataStores, as ImageData is not compatible with DataStores on its own. This also reduces the amount of data that needs to be stored or transferred.

# Parameters

### ImageData: [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
* The `ImageData` object to compress.

### CompressionLevel: `number`?
* Determines the compression level used when compressing the image.
* Accepts values ranging from **-7 to 22**.
* Higher values generally produce smaller compressed data but take longer to compress.
* Lower values prioritise compression speed over compression ratio.
* Defaults to `2` if omitted.

# Returns

### `CompressedImageData`
* The compressed image data, returned as a small table.
* Contains the following fields:

  * `Pixels` — The compressed pixel buffer.
  * `Width` — The original image width, in pixels.
  * `Height` — The original image height, in pixels.
  * `_Version` — The compressed data format version.

# Code Samples

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CanvasDraw = require(ReplicatedStorage:WaitForChild("CanvasDraw"))

local ImageData = CanvasDraw.GetImageData(ReplicatedStorage.Textures["Wall.png"])

-- Compress the image data
local CompressedImage = CanvasDraw.CompressImageData(ImageData)

-- Alternatively, specify a compression level
-- local CompressedImage = CanvasDraw.CompressImageData(ImageData, 10)
```