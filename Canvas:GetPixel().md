> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / GetPixel

> [!WARNING]
> **Deprecated:** This method is deprecated and shouldn't be used for new work. Please use [Canvas:GetRGBA()](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:GetRGBA()) instead.

```lua
Canvas:GetPixel(
    Point: Vector2
): Color3?
```

* Returns the `Color3` value of the pixel at the specified canvas position.
* The coordinates are rounded to the nearest integer.
* Returns `nil` if the specified position is outside the canvas boundaries.

# Parameters

### Point: `Vector2`
* The position of the pixel to retrieve.

# Returns

`Color3?`
* The colour of the specified pixel.
* Returns `nil` if the position is outside the canvas boundaries.