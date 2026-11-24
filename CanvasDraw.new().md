> # CanvasDraw / new


```lua
CanvasDraw.new(
    Parent: Instance?, Resolution: Vector2?, CanvasColour: Color3?, Blur: boolean?
)
```
* Constructs and returns a canvas class/object.

* The parent can be the following: 
  * GuiObject *(such as a Frame)*
  * MeshPart
  * Decal
  * Texture
  * SurfaceAppearance
  * nil *(none)*
* **NOTE:** This function may fail to create and return a canvas if the [EditableImage](https://create.roblox.com/docs/reference/engine/classes/EditableImage) memory budget is exceeded

# Parameters

### Parent: $Instance$?
The instance that the Canvas will be parented and rendered to.
The parent can be the following: 
  * GuiObject *(such as a Frame)*
  * MeshPart
  * Decal
  * Texture
  * SurfaceAppearance
  * nil *(none)*

### Resolution: $Vector2$?
The instance that the Canvas will be parented and rendered to.
The parent can be the following: 
  * GuiObject *(such as a Frame)*
  * MeshPart
  * Decal
  * Texture
  * SurfaceAppearance
  * nil *(none)*

# Returns

# Code Samples

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CanvasDraw = require(ReplicatedStorage:WaitForChild("CanvasDraw"))

local Gui = script.Parent
local Canvas = CanvasDraw.new(Gui.Frame, Vector2.new(320, 240), )
```