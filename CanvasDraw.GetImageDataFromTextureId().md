
> # [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvasdraw) / GetImageDataFromTextureId

```lua
CanvasDraw.GetImageDataFromTextureId(
    TextureId: string | number, MaxWidth: number?, MaxHeight: number?
) : ImageData?
```
* Loads an image asset using its asset ID and converts it into an [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) object.
* Accepts both numeric asset IDs and Roblox asset URI strings.
* This method uses `AssetService` through `CanvasDraw.GetImageDataFromContent()` and may yield while loading the requested asset.

* **NOTE:** This method may fail to return an [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) object if the user or experience does not own the requested asset, or if `AssetService` encounters an error.
* **NOTE:** An error will be thrown if an invalid `TextureId` type is provided.

# Parameters

### TextureId: `string | number`
* The asset ID or URI of the image to load.
* Accepts the following formats:
  * `number` — A plain numeric asset ID.
  * `string` — A Roblox asset URI (e.g. `"rbxassetid://1234567890"`).

### MaxWidth: `number`?
* The maximum allowed width of the resulting image, in pixels.
* If the original image exceeds this limit, it will be rescaled to fit while maintaining its aspect ratio.
* Defaults to the original image width.

### MaxHeight: `number`?
* The maximum allowed height of the resulting image, in pixels.
* If the original image exceeds this limit, it will be rescaled to fit while maintaining its aspect ratio.
* Defaults to the original image height.

# Returns

[`ImageData?`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
* The loaded image, returned as an `ImageData` object.
* Returns `nil` if the image could not be loaded or converted successfully.

# Code Samples

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CanvasDraw = require(ReplicatedStorage:WaitForChild("CanvasDraw"))

-- Load an image using a numeric asset ID
local ImageData = CanvasDraw.GetImageDataFromTextureId(1234567890)

-- Alternatively, use a Roblox asset URI string
-- local ImageData = CanvasDraw.GetImageDataFromTextureId("rbxassetid://1234567890")

if ImageData then
    local Canvas = CanvasDraw.new(script.Parent, ImageData.Resolution)
    Canvas:DrawImageXY(0, 0, ImageData)
end
```
