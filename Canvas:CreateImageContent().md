> # Canvas / CreateImageContent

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
-- Generate image content on the server.
local ImageContent = Canvas:CreateImageContent()

-- Apply it to a Decal.
Decal.ColorMapContent = ImageContent
```