> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / SetPixel

```lua
Canvas:SetPixel(
    X: number, Y: number, Colour: Color3
)
```

* Sets the colour of a pixel at the specified canvas coordinates.
* The `Colour` parameter accepts a `Color3` value.
* **NOTE:** Using a Color3 value to draw a pixel can be very slow when called in bulk. Use this method sparingly or use a faster alternative such as [`SetRGBA()`](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:SetRGBA())

# Parameters

### X: `number`
* The horizontal coordinate of the pixel to modify.

### Y: `number`
* The vertical coordinate of the pixel to modify.

### Colour: `Color3`
* The colour to assign to the pixel.

# Returns

`none`
* This method does not return a value.

# Code Samples

```lua
-- Set the pixel at coordinates (10, 20) to red.
Canvas:SetPixel(10, 20, Color3.fromRGB(255, 0, 0))
```