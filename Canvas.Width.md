> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / Width

```lua
Canvas.Width: number
```
* The current width of the canvas, measured in pixels.
* This property is read-only and is automatically updated when the canvas is resized.

# Code Samples

```lua
-- Retrieve the current canvas width.
local Width = Canvas.Width

-- Draw a vertical line through the horizontal centre of the canvas.
local CentreX = Width / 2

Canvas:DrawLine(
    Vector2.new(CentreX, 0),
    Vector2.new(CentreX, Canvas.Height),
    Color3.new(1, 1, 1),
    1
)
```