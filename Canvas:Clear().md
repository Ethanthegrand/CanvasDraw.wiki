> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / Clear

```lua
Canvas:Clear()
```
* Replaces every pixel on the canvas with its default background colour, stored in `Canvas.CanvasColour`.
* Effectively resets the canvas to its original background colour without changing its resolution or other properties.

# Returns

* None.

# Code Samples

```lua
-- Draw some shapes onto the canvas.
Canvas:DrawCircle(
    Vector2.new(100, 100),
    50,
    Color3.fromRGB(255, 80, 80),
    1,
    true
)

Canvas:DrawRectangle(
    Vector2.new(150, 50),
    Vector2.new(220, 150),
    Color3.fromRGB(80, 160, 255),
    1,
    true
)

-- Clear the canvas, removing the shapes and restoring its background colour.
Canvas:Clear()
```