> # [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvasdraw) / GetRGBAFromColourU32

```lua
CanvasDraw.GetRGBAFromColourU32(
    ColourU32: number
): number, number, number, number
```
* Extracts the red, green, blue, and alpha channels from a 32-bit unsigned integer representing an RGBA colour.
* Returns four separate numbers in the order `R, G, B, A`.
* Each returned channel is normalised to a range between `0` and `1`.

# Parameters

### ColourU32: `number`
* The 32-bit unsigned integer representing the RGBA colour to extract.

# Returns

### `R: number`
* The red channel value, between `0` and `1`.

### `G: number`
* The green channel value, between `0` and `1`.

### `B: number`
* The blue channel value, between `0` and `1`.

### `A: number`
* The alpha channel value, between `0` and `1`.

# Code Samples

```lua
-- Extract the RGBA channels from a colour integer.
local ColourU32 = CanvasDraw.GetColourU32(1, 0.5, 0.25, 1)

local R, G, B, A = CanvasDraw.GetRGBAFromColourU32(ColourU32)

-- Use the extracted values to set a pixel.
Canvas:SetRGBA(10, 10, R, G, B, A)
```