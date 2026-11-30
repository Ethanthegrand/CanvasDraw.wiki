> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / DrawFastImageRect

```lua
Canvas:DrawFastImageRect(
    ImageData: ImageData,
    Point: Vector2,
    RectOffset: Vector2,
    RectSize: Vector2
)
```

* Draws a rectangular portion of an [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) object directly onto the canvas.
* Provides a significantly faster and simpler alternative to `Canvas:DrawImageRect()`.
* Intended for efficiently drawing cropped images and individual sprites from spritesheets.
* `RectOffset` specifies the top-left position of the region to copy from the source image, while `RectSize` specifies its width and height.
* Both `RectOffset` and `RectSize` are measured in pixels.
* The selected region must fit entirely within the source image's boundaries. Otherwise, a warning is issued and nothing is drawn.
* The image is automatically clipped when it extends beyond the canvas boundaries.
* Copies pixel data directly without scaling, flipping, or alpha blending.
* Existing canvas pixels are replaced by the copied image pixels, including their alpha values.

# Parameters

### ImageData: [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
* The source image containing the region to draw.

### Point: `Vector2`
* The top-left position where the cropped image will be drawn on the canvas.

### RectOffset: `Vector2`
* The top-left position of the region to copy from the source image, measured in pixels.

### RectSize: `Vector2`
* The width and height of the region to copy from the source image, measured in pixels.

# Returns

* None.

# Code Samples

### Simple Spritesheet Animation Player
```lua
local RunService = game:GetService("RunService")

local SpriteSheet = CanvasDraw.GetImageData(script["Spritesheet.png"]) -- A 256x32 image. Containing 8 frames of 32×32 segments arranged horizontally

local FrameWidth = 32
local FrameHeight = 32
local FrameCount = 8

local FrameDuration = 0.1 -- Seconds per frame (10 FPS)

local CurrentFrame = 0
local ElapsedTime = 0

while true do
    task.wait(FrameDuration)
    -- Clear the previous frame.
    Canvas:Clear()

    -- Calculate the current frame's spritesheet offset.
    local RectOffset = Vector2.new(CurrentFrame * FrameWidth, 0)

    -- Draw the current animation frame.
    Canvas:DrawFastImageRect(
        SpriteSheet,
        Vector2.new(100, 100),
        RectOffset,
        Vector2.new(FrameWidth, FrameHeight)
    )
end
```