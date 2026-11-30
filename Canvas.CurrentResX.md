> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / CurrentResX

> [!WARNING]
> **Deprecated:** This property is deprecated and shouldn't be used for new work. Please use [Canvas.Width](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas.Width) instead.

```lua
Canvas.CurrentResX: number
```
* The current width of the canvas, measured in pixels.
* This property is read-only and is automatically updated when the canvas is resized.

# Code Samples

```lua
-- Retrieve the current canvas width.
local Width = Canvas.CurrentResX

-- Draw a vertical line through the horizontal centre of the canvas.
local CentreX = Width / 2

Canvas:DrawLine(
    Vector2.new(CentreX, 0),
    Vector2.new(CentreX, Canvas.CurrentResY),
    Color3.new(1, 1, 1),
    1
)
```