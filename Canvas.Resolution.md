> # Canvas / Resolution

```lua
Canvas.Resolution: Vector2
```
* The current resolution of the canvas, represented as a `Vector2`.
* This property is read-only. To change the canvas resolution, use `Canvas:Resize()`.

# Code Samples

```lua
-- Retrieve the current canvas resolution.
local Resolution = Canvas.Resolution

-- Get the individual width and height values.
local Width = Resolution.X
local Height = Resolution.Y

print("Canvas resolution:", Width, "x", Height)

-- Resize the canvas to double its current resolution.
Canvas:Resize(Resolution * 2)
```