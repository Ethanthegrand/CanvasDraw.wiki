> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / DrawRotatedImage

```lua
Canvas:DrawRotatedImage(
    ImageData: ImageData,
    Angle: number,
    Point: Vector2?,
    PivotPoint: Vector2?,
    Scale: Vector2?
)
```

* Draws an image onto the canvas with rotation, scaling, and pivot positioning.
* `Angle` determines the rotation of the image.
* `Point` specifies the position of the image's pivot point on the canvas.
* `PivotPoint` determines the pivot's position relative to the image, using normalized coordinates between `0` and `1`.
  * `Vector2.new(0, 0)` rotates around the image's top-left corner.
  * `Vector2.new(0.5, 0.5)` rotates around the image's centre.
  * `Vector2.new(1, 1)` rotates around the image's bottom-right corner.
* `Scale` controls the horizontal and vertical scaling of the image before rotation.
* All optional parameters have defaults, allowing the image to be drawn at its original size and position without additional configuration.

# Parameters

### ImageData: [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
* The image data to draw onto the canvas.

### Angle: `number`
* The rotation angle of the image.
* Uses the angle units and direction expected by the underlying rotation function.

### Point: `Vector2`?
* The position of the pivot point on the canvas.
* Defaults to `Vector2.new(1, 1)`.

### PivotPoint: `Vector2`?
* The normalized pivot position within the image.
* Defaults to `Vector2.new(0, 0)`.

### Scale: `Vector2`?
* The horizontal and vertical scaling factors.
* Defaults to `Vector2.new(1, 1)`.

# Returns

* None.

# Code Samples

```lua
-- Animate an image rotating around its centre.
local Gui = script.Parent
local Frame = Gui:WaitForChild("CanvasFrame")

local CanvasDraw = require(Gui:WaitForChild("CanvasDraw"))

local Image = CanvasDraw.GetImageData(script:WaitForChild("Image.png"))

local Canvas = CanvasDraw.new(Frame, Vector2.new(512, 512))

local Rot = 0

Canvas.OnRendered:Connect(function(DeltaTime)
	Rot += 0.5 * DeltaTime -- Rotate the image
	local Size = math.sin(Rot * 3) / 2 + 1

	Canvas:Clear()
	Canvas:DrawRotatedImageXY(Image, Rot, 256, 256, 0.5, 0.5, Size, Size)
end)
```