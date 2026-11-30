> # [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvasdraw) / new


```lua
CanvasDraw.new(
    Parent: Instance?, Resolution: Vector2?, CanvasColour: Color3?, Blur: boolean?
)
```
* Constructs and returns a [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) object.

* **NOTE:** This function may fail to create and return a canvas object [EditableImage](https://create.roblox.com/docs/reference/engine/classes/EditableImage) memory budget is exceeded

# Parameters

### Parent: `Instance`?
* The instance that the Canvas will be parented and rendered to.
* The parent can be the following: 
   * GuiObject *(such as a Frame)*
   * MeshPart
   * Decal
   * Texture
   * SurfaceAppearance
   * nil *(none)*

### Resolution: `Vector2`?
* How large the canvas resolution will be in pixels.
* **1024x1024 max (2048x2048 for plugins)**
* Defaults to `Vector2.new(100, 100)`

### CanvasColour: `Color3`?
* The default canvas colour.
* Defaults to the parented frame's background colour *(or white)*

### Blur: `boolean`?
* Determines the pixel sampling mode for the rendered image. If set to true, the canvas will be blurry instead of having sharp pixels.
* Defaults to `false` *(pixelated)*

# Returns

[`Canvas`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas)
* The created canvas object.
* May also return as `nil` if the editable memory budget has been exceeded

# Code Samples

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CanvasDraw = require(ReplicatedStorage:WaitForChild("CanvasDraw"))

local Gui = script.Parent

-- Create a canvas with a light blue background
local Canvas = CanvasDraw.new(Gui.Frame, Vector2.new(640, 480), Color3.new(0.5, 0.5, 1))

-- Draw a red circle
Canvas:DrawCircleXY(320, 240, 16, Color3.new(1, 0, 0))
```