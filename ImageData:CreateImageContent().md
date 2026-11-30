> # [ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) / CreateImageContent

```lua
ImageData:CreateImageContent(): Content [YIELDS]
```

* Creates a baked, static `Content` object from the `ImageData` pixel data.
* The returned content can be assigned to image content properties on instances such as `Decal`, `Texture`, `ImageLabel`, and `MeshPart`.
* The generated content behaves similarly to an image asset ID, but only persists for the lifetime of the current DataModel / server.
* If called from the server, the generated content replicates to all clients.
* **NOTE:** The image resolution must not exceed `1024 × 1024` pixels.
* **NOTE:** This method yields while generating the content.

# Parameters

This method does not take any parameters.

# Returns

`Content`
* The generated image content.
* Returns `Content.none` if the image resolution exceeds the limit or an EditableImage cannot be created due to editable memory limits.
* May return blank content if content generation fails.

# Code Samples

```lua
local ImageContent = ImageData:CreateImageContent()

-- Assign the generated content to an ImageLabel.
local ImageLabel = Instance.new("ImageLabel")
ImageLabel.Size = UDim2.fromOffset(256, 256)
ImageLabel.ImageContent = ImageContent
ImageLabel.Parent = script.Parent
```