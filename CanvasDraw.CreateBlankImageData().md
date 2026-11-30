> # [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvasdraw) / CreateBlankImageData


```lua
CanvasDraw.CreateBlankImageData(
    Width: number, Height: number
) : ImageData
```
* Creates and returns a blank [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) object with the specified dimensions.
* The generated image is fully white and opaque.

# Parameters

### Width: `number`
* The width of the resulting image, in pixels.

### Height: `number`
* The height of the resulting image, in pixels.

# Returns

[`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
* The newly created `ImageData` object.
* Contains a fully opaque white image with the specified resolution.

# Code Samples

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CanvasDraw = require(ReplicatedStorage:WaitForChild("CanvasDraw"))

-- Create a blank 512x512 image
local ImageData = CanvasDraw.CreateBlankImageData(512, 512)

ImageData:TintRGB(1, 0, 0, 0.5) -- Tint the blank image by 50% red, creating a pink-ish flat texture
```