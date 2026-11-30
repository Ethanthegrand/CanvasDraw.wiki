> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / DrawPixel

> [!WARNING]
> **Deprecated:** This method is deprecated and shouldn't be used for new work. Please use [Canvas:SetRGBA()](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:SetRGBA()) instead.

```lua
Canvas:DrawPixel(
    Point: Vector2, Colour: Color3
): Vector2?
```

* Draws a single pixel at the specified canvas position using the supplied colour.
* The coordinates are rounded up to the nearest integer.
* Does nothing if the specified position is outside the canvas boundaries.

# Parameters

### Point: `Vector2`
* The position of the pixel to draw.

### Colour: `Color3`
* The colour to apply to the pixel.

# Returns

`Vector2?`
* Returns the original `Point` if the pixel was successfully drawn.
* Returns `nil` if the position is outside the canvas boundaries.