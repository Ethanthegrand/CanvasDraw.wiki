> # [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvasdraw) / CreateSaveObject


```lua
CanvasDraw.CreateSaveObject(
    ImageData: ImageData
) : Instance
```
* Compresses an [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) object and creates a physical SaveObject (modified `Folder` instance) containing the compressed image data.
* The resulting instance can be stored anywhere within your place and loaded back into CanvasDraw using `CanvasDraw.GetImageData()`.
* Intended primarily for plugin use.

* **NOTE:** This function is only compatible with Roblox Studio's plugin/edit context. It cannot be used while the game is running or outside of Studio.

# Parameters

### ImageData: [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
* The [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) object to compress and save.

# Returns

### `Instance`
* The newly created SaveObject, returned as a modified `Folder` instance.
* Contains the compressed image data, split into individual `ModuleScript` chunks.
* Can be parented and stored within your place for later use with `CanvasDraw.GetImageData()`.

# Code Samples

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CanvasDraw = require(ReplicatedStorage:WaitForChild("CanvasDraw"))

-- Create a blank image
local ImageData = CanvasDraw.CreateBlankImageData(320, 240)

-- Create a SaveObject containing the image data
local SaveObject = CanvasDraw.CreateSaveObject(ImageData)
SaveObject.Name = "TestSave123"
SaveObject.Parent = ReplicatedStorage.Saves

-- Load the image data back from the SaveObject
local LoadedImageData = CanvasDraw.GetImageData(SaveObject)
```