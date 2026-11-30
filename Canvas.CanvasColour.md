> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / CanvasColour

```lua
Canvas.CanvasColour: Color3
```
* The default background colour assigned to the canvas when it is created.
* This property is read-only and cannot be changed directly after the canvas has been constructed.
* The canvas can be cleared back to this colour using `Canvas:Clear()`.

# Code Samples

```lua
-- Retrieve the canvas's default background colour.
local BackgroundColour = Canvas.CanvasColour

-- Print its RGB values.
print("Canvas background:", BackgroundColour.R, BackgroundColour.G, BackgroundColour.B)

-- Clear the canvas, restoring its default background colour.
Canvas:Clear()
```