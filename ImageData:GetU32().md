> # [ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) / GetU32

```lua
ImageData:GetU32(
    X: number, Y: number
): number
```

* Returns the pixel colour at the specified coordinates as a packed 32-bit unsigned integer.
* The returned value contains the pixel's RGBA colour data, with each component occupying 8 bits (0–255).

# Parameters

### X: `number`
* The horizontal pixel coordinate.

### Y: `number`
* The vertical pixel coordinate.

# Returns

`number`
* The packed 32-bit unsigned integer representing the pixel's RGBA colour.

# Code Samples

```lua
-- Retrieve the packed colour value of a pixel.
local PixelColour = ImageData:GetU32(10, 10)

-- Print the packed colour value.
print(PixelColour)
```