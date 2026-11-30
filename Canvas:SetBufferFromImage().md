> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / SetBufferFromImage

```lua
Canvas:SetBufferFromImage(ImageData: ImageData)
```

* Copies the pixel data from an [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) object directly onto the canvas.
* Provides a significantly faster alternative to `Canvas:DrawImage()` by avoiding per-pixel drawing operations.
* Does not support positioning, scaling, or other image transformations.
* The `ImageData` resolution must exactly match the canvas resolution.
* The image replaces the existing canvas contents rather than blending with them.

# Parameters

### ImageData: [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
* The image data to copy onto the canvas.
* Its width and height must match the canvas's current resolution.

# Returns

* None.

# Code Samples

```lua
-- Create an image matching the canvas resolution.
local ImageData = CanvasDraw.CreateBlankImageData(
    Canvas.CurrentResX,
    Canvas.CurrentResY
)

-- Fill the image with a gradient.
for Y = 1, ImageData.Height do
    for X = 1, ImageData.Width do
        local R = X / ImageData.Width
        local G = Y / ImageData.Height

        ImageData:SetRGBA(X, Y, R, G, 0.5, 1)
    end
end

-- Copy the image directly onto the canvas.
Canvas:SetBufferFromImage(ImageData)
```