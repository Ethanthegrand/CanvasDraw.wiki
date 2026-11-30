> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / DrawLine

```lua
Canvas:DrawLine(
    PointA: Vector2, PointB: Vector2,
    Colour: Color3, Alpha: number?,
    Thickness: number?, LineType: LineType?
)
```
* Draws a line between two points on the canvas.
* Supports both standard one-pixel lines and thicker polygon-based lines.
* When `Thickness` is omitted or less than `1`, a fast Bresenham line algorithm is used.
* When `Thickness` is `1` or greater, a custom triangle-based method is used to construct the line.
* The optional `LineType` parameter determines the shape of the line and its end caps:
  * `CanvasDraw.LineTypes.Flat` – Normal line with no end caps.
  * `CanvasDraw.LineTypes.Circle` – Normal line with round end caps (default).
  * `CanvasDraw.LineTypes.Square` – A line with box/square ends.

# Parameters

### PointA: `Vector2`
* The starting position of the line.

### PointB: `Vector2`
* The ending position of the line.

### Colour: `Color3`
* The colour of the line.

### Alpha: `number`?
* The alpha value of the line, between `0` and `1`.
* Defaults to `1` (fully opaque).

### Thickness: `number`?
* Determines the thickness of the line in pixels.
* Values below `1`, or an omitted value, produce a standard one-pixel Bresenham line.
* Values of `1` or greater produce a thicker polygon-based line.

### LineType: `LineType`?
* Determines the shape of the line's ends when using a thickness of `1` or greater.
* Accepts values from `CanvasDraw.LineTypes`.
* Defaults to `CanvasDraw.LineTypes.Circle`.
* Available values:
  * `Flat` – Line with no end caps.
  * `Circle` – Line with round end caps.
  * `Square` – Line with box/square end caps.
* Boolean values are also accepted for backwards compatibility and are treated as `Circle`.

# Returns

* None.

# Code Samples
### Simple Drawing Program
```lua
local Players = game:GetService("Players")
local LocalPlr = Players.LocalPlayer

local Gui = script.Parent
local Frame = Gui.CanvasFrame

local CanvasDraw = require(Gui:WaitForChild("CanvasDraw"))

local Mouse = LocalPlr:GetMouse()

local DrawColour = Color3.new(0, 0, 0)
local Radius = 5

-- Main
local MouseDown = false
local LastMousePoint

local Resolution = Vector2.new(1024, 1024)
local ResX, ResY = Resolution.X, Resolution.Y

local Canvas = CanvasDraw.new(Frame, Resolution)

Mouse.Move:Connect(function()
	local MousePoint = Canvas:GetMousePoint()

	-- Check if we have a valid point on the canvas and the mouse button is being held down
	if MousePoint and MouseDown then 

		-- Draw a line between the last mouse point and the current mouse point to avoid gaps from dragging the mouse too quickly
		if LastMousePoint then
			Canvas:DrawLine(LastMousePoint, MousePoint, DrawColour, 1, Radius)
		end

		LastMousePoint = MousePoint
	end
end)

Mouse.Button1Down:Connect(function()
	MouseDown = true

	local MousePoint = Canvas:GetMousePoint()

	-- For those who like dots
	if MousePoint then
		LastMousePoint = MousePoint
		Canvas:DrawCircle(MousePoint, Radius, DrawColour)
	end
end)

Mouse.Button1Up:Connect(function()
	LastMousePoint = nil
	MouseDown = false
end)