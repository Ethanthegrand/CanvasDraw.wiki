> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / Height

```lua
Canvas.Height: number
```
* The current height of the canvas, measured in pixels.
* This property is read-only and is automatically updated when the canvas is resized.

# Code Samples

```lua
-- Retrieve the current canvas height.
local Height = Canvas.Height

-- Draw a horizontal line through the vertical centre of the canvas.
local CentreY = Height / 2

Canvas:DrawLine(
    Vector2.new(0, CentreY),
    Vector2.new(Canvas.Width, CentreY),
    Color3.new(1, 1, 1),
    1
)
```