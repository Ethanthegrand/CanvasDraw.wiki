> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / DrawTexturedTriangle

```lua
Canvas:DrawTexturedTriangle(
    PointA: Vector2,
    PointB: Vector2,
    PointC: Vector2,
    UV1: Vector2,
    UV2: Vector2,
    UV3: Vector2,
    ImageData: ImageData,
    Z1: number?,
    Z2: number?,
    Z3: number?,
    Brightness: number?
)
```

* Draws a textured triangle between three points using UV coordinates from the supplied [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata).
* UV coordinates range from `0` to `1` on each axis, where `(0, 0)` represents the top-left corner and `(1, 1)` represents the bottom-right corner of the image.
* Intended for 3D rendering and 2D textured polygons.
* Optional `Z` parameters enable perspective-correct texture mapping, reducing the distortion associated with affine texture mapping.
* Supports image transparency, but does not perform alpha blending.
* Optional `Brightness` adjusts the brightness of the rendered texture. Useful for simple shading in 3D rendering.

# Parameters

### PointA: `Vector2`
* The first vertex position on the canvas.

### PointB: `Vector2`
* The second vertex position on the canvas.

### PointC: `Vector2`
* The third vertex position on the canvas.

### UV1: `Vector2`
* The texture coordinates corresponding to `PointA`.

### UV2: `Vector2`
* The texture coordinates corresponding to `PointB`.

### UV3: `Vector2`
* The texture coordinates corresponding to `PointC`.

### ImageData: [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
* The image used as the triangle's texture.

### Z1: `number?`
* The depth value associated with `PointA`. 
* Defaults to `1`.

### Z2: `number?`
* The depth value associated with `PointB`.
* Defaults to `1`.

### Z3: `number?`
* The depth value associated with `PointC`.
* Defaults to `1`.

### Brightness: `number?`
* The brightness multiplier applied to the texture. 
* Defaults to `1`.

# Returns

* None.

# Code Samples

### 3D Textured Spinning Cube

```lua
local RunService = game:GetService("RunService")
local Mouse = game:GetService("Players").LocalPlayer:GetMouse()

local Gui = script.Parent
local Frame = Gui:WaitForChild("CanvasFrame")

local CanvasDraw = require(Gui:WaitForChild("CanvasDraw"))

local Width, Height = 512, 512 -- Resolution
local Canvas = CanvasDraw.new(Frame, Vector2.new(Width, Height), Color3.new(0, 0, 0), false)

-- Cube render settings
local Distance = 3
local CameraDirection = Vector3.new(0, 0, 1)
local LightDirection = Vector3.new(0, 0, 1).Unit

local Texture = CanvasDraw.GetImageData(script:WaitForChild("CubeTexture.png"))

-- Debugging
local TexturePerspectiveCorrection = true
local ShadingEnabled = true
local WireframeMode = false
local DebugFont = CanvasDraw.Fonts.CodepageLarge
local FontColour = Color3.new(1, 1, 1)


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

-- UV coordinates for texturing
local UVs = {
	Vector2.new(0, 0),
	Vector2.new(1, 0),
	Vector2.new(1, 1),
	Vector2.new(0, 0),
	Vector2.new(1, 1),
	Vector2.new(0, 1),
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

				UV1 = UVs[I],
				UV2 = UVs[I + 1],
				UV3 = UVs[I + 2],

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
		local Brightness = ShadingEnabled and math.clamp(-LightDirection:Dot(Normal), 0, 1)
		
		if WireframeMode then
			-- Draw outlines
			Canvas:DrawTriangle(A, B, C, Color3.new(1, 0, 0), nil, false)
		else
			-- Draw textured triangle
			if TexturePerspectiveCorrection then
				Canvas:DrawTexturedTriangle(A, B, C,
					Triangle.UV1, Triangle.UV2, Triangle.UV3,
					Texture, 
					Triangle.A.Z, Triangle.B.Z, Triangle.C.Z, -- Add depth values from each of the corresponding triangle vertices to correct distortion
					Brightness
				)
			else
				Canvas:DrawTexturedTriangle(A, B, C,
					Triangle.UV1, Triangle.UV2, Triangle.UV3,
					Texture, 
					nil, nil, nil, -- No Z values will result in distortion from affine texture mapping
					Brightness
				)
			end
		end
		
	end
	
	-- Text
	local MappingText = TexturePerspectiveCorrection and "Perspective" or "Affine"
	Canvas:DrawTextXY("Texture Mapping: " .. MappingText, 
		5, 5, FontColour, DebugFont)
	
	Canvas:DrawTextXY("Zoom: " .. Distance, 5, 24, FontColour, DebugFont)
	
	if WireframeMode then
		Canvas:DrawTextXY("Wireframe Mode", 5, Canvas.CurrentResY - 17, Color3.new(0, 1), DebugFont)
	end
end

-- Inputs for debugging
game:GetService("UserInputService").InputBegan:Connect(function(Inp)
	if Inp.KeyCode == Enum.KeyCode.P then
		TexturePerspectiveCorrection = not TexturePerspectiveCorrection
	elseif Inp.KeyCode == Enum.KeyCode.V then
		ShadingEnabled = not ShadingEnabled
	elseif Inp.KeyCode == Enum.KeyCode.T then
		WireframeMode = not WireframeMode
	end
end)

Mouse.WheelForward:Connect(function()
	Distance += 0.25
	Distance = math.clamp(Distance, 1.75, 10)
end)

Mouse.WheelBackward:Connect(function()
	Distance -= 0.25
	Distance = math.clamp(Distance, 1.75, 10)
end)

-- Main render loop
Canvas.OnRendered:Connect(function(DeltaTime)
	AngleX += DeltaTime * 0.7
	AngleY += DeltaTime * 1

	Render()
end)
```