
> # [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvasdraw) / GetImageData

```lua
CanvasDraw.GetImageData(
    SaveObject: Instance, SlowLoad: boolean?
) : ImageData
```
* Reads the selected SaveObject's compressed image data and converts it into an [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) object.
* Supports backwards compatibility with older CanvasDraw SaveObjects.
* [OSGL](https://github.com/osgl-rbx/osgl) texture modules are also compatible.

* **NOTE:** If the SaveObject is corrupted or is not a valid image object, this function will warn and return `nil`.

# Parameters

### SaveObject: `Instance`
* The Instance containing the saved image data.
* Supports the following formats:
  * CanvasDraw SaveObject (any version)
  * [OSGL](https://github.com/osgl-rbx/osgl) texture module (`ModuleScript`)

### SlowLoad: `boolean`?
* Determines whether the image data should be decompressed gradually.
* When set to `true`, this method will yield periodically while decompressing the image data to reduce lag spikes, particularly with larger images.
* Recommended for images above **1024x1024**.
* Defaults to `false` *(decompresses immediately)*.

# Returns

[`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
* The decompressed image data, returned as an `ImageData` object.
* Returns `nil` if the SaveObject is corrupted or cannot be read.

# Code Samples

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CanvasDraw = require(ReplicatedStorage:WaitForChild("CanvasDraw"))

local Gui = script.Parent
local SaveObject = ReplicatedStorage:WaitForChild("CoolImage.jpg") -- Your SaveObject instance

-- Load the saved image data content from the instance
local ImageData = CanvasDraw.GetImageData(SaveObject)

-- Create a canvas using the loaded image's resolution
local Canvas = CanvasDraw.new(Gui.Frame, ImageData.Resolution)

-- Draw the loaded image
Canvas:DrawImage(ImageData)
```
