> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / CreateImageDataFromCanvas

```lua
Canvas:CreateImageDataFromCanvas(PointA: Vector2?, PointB: Vector2?): ImageData
```

* Creates and returns a new [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) object containing a copy of the canvas pixels.
* Can extract either the entire canvas or a rectangular region specified by two points.
* If no points are provided, the entire canvas is copied.
* The supplied coordinates are rounded up to the nearest integer.

# Parameters

### PointA: `Vector2?`
* The position of the first corner of the region to extract.
* Defaults to `Vector2.new(1, 1)`.

### PointB: `Vector2?`
* The position of the opposite corner of the region to extract.
* Defaults to the bottom-right corner of the canvas (`Vector2.new(Width, Height)`).

# Returns

[`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
* A new `ImageData` object containing the extracted canvas pixels.

# Code Samples

```lua
-- Copy the entire canvas into a new ImageData object.
local Image = Canvas:CreateImageDataFromCanvas()
```

```lua
-- Extract a 100x100 region from the canvas.
local Image = Canvas:CreateImageDataFromCanvas(
    Vector2.new(51, 51),
    Vector2.new(150, 150)
)

print("Image dimensions:", Image.Width, Image.Height)
```