> # [ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) / GetRGBA

```lua
ImageData:GetRGBA(
    X: number, Y: number
): number, number, number, number
```

* Returns the colour of the pixel at the specified coordinates.
* The returned values are separate red, green, blue, and alpha components, in that order.
* Each component is normalized to the range `0–1`.

# Parameters

### X: `number`
* The horizontal pixel coordinate.

### Y: `number`
* The vertical pixel coordinate.

# Returns

`number, number, number, number`
* The pixel's red, green, blue, and alpha components, in that order.
* Each component is normalized to the range `0–1`.

# Code Samples

```lua
-- Retrieve the colour components of a pixel.
local R, G, B, A = ImageData:GetRGBA(10, 10)

-- Print the pixel's colour.
print(R, G, B, A)
```