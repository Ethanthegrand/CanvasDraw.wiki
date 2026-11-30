
> # [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvasdraw) / GetImageDataFromContent

```lua
CanvasDraw.GetImageDataFromContent(
    ImageContent: Content, MaxWidth: number?, MaxHeight: number?
) : ImageData?
```
* Loads an image from a Roblox `Content` object and converts it into an [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) object.
* Uses `AssetService:CreateEditableImageAsync()` to load the image, then reads its pixel data into an [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) object.
* Optionally rescales the resulting image to fit within the specified maximum dimensions while maintaining its original aspect ratio.

* **NOTE:** This method may yield while loading the image through `AssetService`.
* **NOTE:** This method may fail if the requested image cannot be loaded or if Roblox's EditableImage memory budget is exceeded. A warning will be issued and `nil` returned if loading fails.

# Parameters

### ImageContent: `Content`
* The Roblox `Content` object representing the image to load.
* Can be created using methods such as:
  * `Content.fromAssetId()` — Creates content from a numeric asset ID.
  * `Content.fromUri()` — Creates content from a Roblox asset URI.

### MaxWidth: `number`?
* The maximum allowed width of the resulting image, in pixels.
* Used together with `MaxHeight` to determine whether the image needs to be rescaled.
* Defaults to the original image width when omitted.

### MaxHeight: `number`?
* The maximum allowed height of the resulting image, in pixels.
* Used together with `MaxWidth` to determine whether the image needs to be rescaled.
* Defaults to the original image height when omitted.

* **NOTE:** Both `MaxWidth` and `MaxHeight` must be provided for rescaling to occur. If either parameter is omitted, the original image resolution will be preserved.

# Returns

[`ImageData?`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
* The loaded image, returned as an `ImageData` object.
* If either a maximum width or height is provided and the original image exceeds either limit, the image will be rescaled to fit within those dimensions while maintaining its aspect ratio.
* Returns `nil` if the image could not be loaded successfully.

# Code Samples

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CanvasDraw = require(ReplicatedStorage:WaitForChild("CanvasDraw"))

-- Create a Content object from an asset ID
local ImageContent = Content.fromAssetId(1234567890)

-- Load the image
local Gui = script.Parent
local ImageData = CanvasDraw.GetImageDataFromContent(ImageContent)

if ImageData then
    local Canvas = CanvasDraw.new(Gui.Frame, ImageData.Resolution)

    -- Draw the loaded image
    Canvas:DrawImage(ImageData)
end
```
