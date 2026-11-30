> # [ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) / SetU32

```lua
ImageData:SetU32(
    X: number, Y: number, Value: number
)
```

* Sets the colour of a pixel  at the specified coordinates using a packed 32-bit unsigned integer.
* The value represents the pixel's RGBA colour, with each colour component occupying 8 bits (0–255).
* Writes directly to the image's internal pixel buffer.

# Parameters

### X: `number`
* The horizontal pixel coordinate.

### Y: `number`
* The vertical pixel coordinate.

### Value: `number`
* The packed 32-bit RGBA colour value to write to the pixel.
* You can generate this value using `CanvasDraw.GetColourU32(R, G, B, A)` or from ImageData using `ImageData:GetU32(X, Y)`.

# Returns

`none`
* This method does not return a value.

# Code Samples

```lua
-- Set a pixel from an image
ImageData:SetU32(10, 10, ImageData:GetU32(1, 1))

-- Set a pixel to semi-transparent blue.
ImageData:SetU32(20, 20, CanvasDraw.GetColourU32(0, 0, 1, 0.5))
```