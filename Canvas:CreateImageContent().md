> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / CreateImageContent

```lua
Canvas:CreateImageContent(): Content
```

* Creates and returns a `Content` object from the canvas's current image.
* The generated content can be assigned to image content properties on instances such as `Decal`, `Texture`, `ImageLabel`, and `MeshPart`.
* Behaves similarly to an image asset ID, allowing the generated image to be used wherever an image `Content` value is accepted.
* The generated content only persists for the lifetime of the current DataModel or server. It is not permanently uploaded as an asset.
* When called from the server, the generated content replicates to connected clients.
* **[YIELDS]** This method yields while generating the image content.

# Returns

`Content`
* A `Content` object representing the generated static image.
* If content generation fails, a warning is emitted and the returned content may be blank.

# Code Samples

```lua
local Part = script.Parent -- Our screen part with a Decal
local CanvasDraw = require(Part:WaitForChild("CanvasDraw"))

-- Create a canvas (Parent not needed)
local Canvas = CanvasDraw.new(nil, Vector2.new(512, 512))
Canvas.AutoRender = false

-- Draw and render
Canvas:DrawCircleXY(256, 256, 64, Color3.new(1))
Canvas:Render()

-- Replicate result to a 'Decal' instance
Part.Decal.ColorMapContent = Canvas:CreateImageContent()
```