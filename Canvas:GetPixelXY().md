> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / GetPixelXY

> [!WARNING]
> **Deprecated:** This method is deprecated and shouldn't be used for new work. Use [`Canvas:GetRGBA()`](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:GetRGBA()) instead.

```lua
Canvas:GetPixelXY(
    X: number, Y: number
): Color3
```

* Returns the colour of the pixel at the specified canvas coordinates as a `Color3`.

# Parameters

### X: `number`
* The horizontal coordinate of the pixel to retrieve.

### Y: `number`
* The vertical coordinate of the pixel to retrieve.

# Returns

`Color3`
* The colour of the specified pixel.