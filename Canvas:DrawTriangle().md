> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / DrawTriangle

```lua
Canvas:DrawTriangle(
    PointA: Vector2,
    PointB: Vector2,
    PointC: Vector2,
    Colour: Color3,
    Alpha: number?,
    Fill: boolean?
)
```

* Draws a triangle using three points on the canvas.
* Supports both filled and outlined triangles.
* When filled, the triangle is rasterised using horizontal scanlines between its vertices.
* When outlined, the three edges are drawn using Bresenham line algorithms.
* The vertices are automatically sorted by their vertical position when drawing filled triangles.
* The `AlphaBlendingMode` property determines how the triangle's colour and transparency interact with existing canvas pixels.
* `Alpha` defaults to `1` (fully opaque).
* `Fill` defaults to `true` when omitted.
* For backwards compatibility, `Alpha` also accepts a boolean value. When supplied, it is interpreted as `Fill`, and alpha defaults to `1`.

# Parameters

### PointA: `Vector2`
* The first vertex of the triangle.

### PointB: `Vector2`
* The second vertex of the triangle.

### PointC: `Vector2`
* The third vertex of the triangle.

### Colour: `Color3`
* The colour of the triangle.

### Alpha: `number`?
* The transparency of the triangle, between `0` and `1`.
* Defaults to `1` (fully opaque).

### Fill: `boolean`?
* Determines whether the triangle is filled or outlined.
* Defaults to `true`.
* Set to `false` to draw only the triangle's edges.

# Returns

* None.

# Code Samples

### Simple Spinning 3D Cube
```lua
local RunService = game:GetService("RunService")

local Gui = script.Parent
local Frame = Gui:WaitForChild("CanvasFrame")

local CanvasDraw = require(Gui:WaitForChild("CanvasDraw"))

local Width, Height = 512, 512 -- Resolution
local Canvas = CanvasDraw.new(Frame, Vector2.new(Width, Height), Color3.new(0, 0, 0), false)

-- Cube render settings
local CubeColour = Color3.new(1, 0, 1)
local Distance = 3
local CameraDirection = Vector3.new(0, 0, 1)
local LightDirection = Vector3.new(0, 0, 1).Unit


-- Cube vertices
local Vertices = {
	Vector3.new(-1, -1, -1),
	Vector3.new( 1, -1, -1),
	Vector3.new( 1,  1, -1),
	Vector3.new(-1,  1, -1),

	Vector3.new(-1, -1,  1),
	Vector3.new( 1, -1,  1),
	Vector3.new( 1,  1,  1),
	Vector3.new(-1,  1,  1),
}

local Sides = {
	{1, 4, 3, 1, 3, 2}, -- Back (-Z)
	{5, 6, 7, 5, 7, 8}, -- Front (+Z)
	{1, 2, 6, 1, 6, 5}, -- Bottom (-Y)
	{4, 8, 7, 4, 7, 3}, -- Top (+Y)
	{1, 5, 8, 1, 8, 4}, -- Left (-X)
	{2, 3, 7, 2, 7, 6}, -- Right (+X)
}

local AngleX = 0
local AngleY = 0

local Scale = math.min(Width, Height) * 0.55

local function RotatePoint(Point, AX, AY) -- Rotates a 3D coordinate
	local CX, SX = math.cos(AX), math.sin(AX)
	local CY, SY = math.cos(AY), math.sin(AY)

	local Y = Point.Y * CX - Point.Z * SX
	local Z = Point.Y * SX + Point.Z * CX

	local X = Point.X * CY + Z * SY
	Z = -Point.X * SY + Z * CY

	return Vector3.new(X, Y, Z)
end

local function Project(Point) -- Converts 3D coordinates into 2D screen-space coordinates
	local Z = Point.Z + Distance
	local Factor = Scale / Z

	return Vector2.new(
		Width / 2 + Point.X * Factor,
		Height / 2 - Point.Y * Factor
	), Z
end


local function Render()
	Canvas:Clear()

	local Transformed = {}

	-- Transform and project vertices
	for I, Vertex in ipairs(Vertices) do
		local Rotated = RotatePoint(Vertex, AngleX, AngleY)
		local Screen, Z = Project(Rotated)

		Transformed[I] = {
			Position = Screen,
			Rotated = Rotated,
			Z = Z,
		}
	end

	local Triangles = {}

	-- Build triangle array
	for _, Face in ipairs(Sides) do
		for I = 1, 6, 3 do
			local A = Transformed[Face[I]]
			local B = Transformed[Face[I + 1]]
			local C = Transformed[Face[I + 2]]

			table.insert(Triangles, {
				A = A,
				B = B,
				C = C,

				Depth = (A.Z + B.Z + C.Z) / 3,
			})
		end
	end

	-- Draw farthest triangles first
	table.sort(Triangles, function(A, B)
		return A.Depth > B.Depth
	end)

	for _, Triangle in ipairs(Triangles) do
		local A = Triangle.A.Position
		local B = Triangle.B.Position
		local C = Triangle.C.Position

		-- Calculate face normal
		local Normal = ((Triangle.B.Rotated - Triangle.A.Rotated):Cross(Triangle.C.Rotated - Triangle.A.Rotated)).Unit
		
		-- Calculate direction towards camera
		local FaceCentre = (Triangle.A.Rotated + Triangle.B.Rotated + Triangle.C.Rotated) / 3

		local CameraPosition = Vector3.new(0, 0, -Distance)
		local CameraDirection = (CameraPosition - FaceCentre).Unit

		-- Backface culling
		if Normal:Dot(CameraDirection) <= 0 then
			continue
		end

		-- Calculate directional lighting
		local Brightness = math.clamp(-LightDirection:Dot(Normal), 0, 1)
		local TriColour = Color3.new(0, 0, 0):Lerp(CubeColour, Brightness)
		
		Canvas:DrawTriangle(A, B, C, TriColour)
	end
end

-- Main render loop
Canvas.OnRendered:Connect(function(DeltaTime)
	AngleX += DeltaTime * 0.7
	AngleY += DeltaTime * 1

	Render()
end)
```