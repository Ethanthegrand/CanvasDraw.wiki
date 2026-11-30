> # Canvas / [CurrentResY](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas)

> [!WARNING]
> **Deprecated:** This property is deprecated and shouldn't be used for new work. Please use [Canvas.Height](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.Height) instead.

```lua
Canvas.CurrentResY: number
```
* The current height of the canvas, measured in pixels.
* This property is read-only and is automatically updated when the canvas is resized.

# Code Samples

```lua
-- Retrieve the current canvas height.
local Height = Canvas.CurrentResY

-- Draw a horizontal line through the vertical centre of the canvas.
local CentreY = Height / 2

Canvas:DrawLine(
    Vector2.new(0, CentreY),
    Vector2.new(Canvas.CurrentResX, CentreY),
    Color3.new(1, 1, 1),
    1
)
```