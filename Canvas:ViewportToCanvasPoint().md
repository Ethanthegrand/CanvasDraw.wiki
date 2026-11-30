> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / ViewportToCanvasPoint

```lua
Canvas:ViewportToCanvasPoint(
    ScreenPosition: Vector2
): Vector2
```

* Converts a screen or viewport position into a pixel position relative to the canvas.
* Automatically accounts for the canvas's displayed size and aspect ratio when converting coordinates.
* Does **not** account for the GUI inset. The supplied position should therefore be in the same coordinate space as `GuiObject.AbsolutePosition`.
* Only compatible with canvases parented to a `ScreenGui`. `SurfaceGui` is not supported.
* **[CLIENT/PLUGIN ONLY]** This function must be called from a client or plugin environment. It is not available on the server.

# Parameters

### ScreenPosition: `Vector2`
* The screen or viewport position to convert, in pixels.
* GUI inset should not be included in the supplied position.

# Returns

`Vector2`
* The converted position relative to the canvas, in canvas pixel coordinates.
* The returned coordinates are rounded up to the nearest integer.
* The result is not restricted to the canvas boundaries, so positions outside the canvas can produce coordinates outside its resolution.

# Code Samples

```lua
-- Convert a screen position into canvas coordinates.
local ScreenPosition = Vector2.new(200, 150)
local CanvasPoint = Canvas:ViewportToCanvasPoint(ScreenPosition)

print("Canvas X:", CanvasPoint.X)
print("Canvas Y:", CanvasPoint.Y)
```

```lua
-- Draw at a converted screen position.
local ScreenPosition = UserInputService:GetMouseLocation()
local CanvasPoint = Canvas:ViewportToCanvasPoint(ScreenPosition)

Canvas:DrawCircle(
    CanvasPoint,
    5,
    Color3.new(1, 0, 0),
    1,
    true
)
```

```lua
-- Convert the position of another GUI object into canvas coordinates.
local GuiPosition = SomeGuiObject.AbsolutePosition
local CanvasPoint = Canvas:ViewportToCanvasPoint(GuiPosition)

Canvas:DrawCircle(CanvasPoint, 5, Color3.new(0, 1, 0), 1, true)
```