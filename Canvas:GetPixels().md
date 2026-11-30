> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / GetPixels

> [!WARNING]
> **Deprecated:** This method is deprecated and shouldn't be used for new work.

```lua
Canvas:GetPixels(
    PointA: Vector2?, PointB: Vector2?
): {Color3}
```

* Returns an array containing the pixel colours from the canvas.
* If both `PointA` and `PointB` are provided, only pixels within the specified rectangular region are returned.
* If neither point is provided, all pixels in the canvas are returned.
* Pixels are retrieved row by row, from left to right and top to bottom.
* Use `Canvas:GetBuffer()` or `Canvas:GetRGB()` / `Canvas:GetRGBA()` instead for newer implementations.

# Parameters

### PointA: `Vector2?`
* The starting corner of the rectangular region to retrieve.
* Used together with `PointB`. If omitted, the entire canvas is retrieved.

### PointB: `Vector2?`
* The opposite corner of the rectangular region to retrieve.
* Used together with `PointA`. If omitted, the entire canvas is retrieved.

# Returns
`{Color3}`
* An array containing the retrieved pixel colours. Pixels outside the canvas boundaries are skipped.