> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / GetMousePoint

```lua
Canvas:GetMousePoint(): Vector2?
```

* Returns the position of the mouse relative to the canvas as a `Vector2`.
* Returns `nil` if the mouse is outside the canvas boundaries.
* Automatically converts the mouse's screen position into canvas pixel coordinates, accounting for the canvas's displayed size and aspect ratio.
* Supports canvases parented to either a `ScreenGui` or a `SurfaceGui`.
* For `SurfaceGui`, the mouse position is determined using a raycast against the surface's adorning part.
* **[CLIENT/PLUGIN ONLY]** This function must be called from a client or plugin environment. It is not available on the server.

# Returns

`Vector2?`
* The mouse position relative to the canvas, in canvas pixel coordinates.
* Returns `nil` if the mouse is outside the canvas boundaries.

# Code Samples

### Simple Drawing Program
```lua
local Players = game:GetService("Players")
local AssetService = game:GetService("AssetService")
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
```