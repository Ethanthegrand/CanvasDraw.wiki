> # [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvasdraw) / GetColourU32

```lua
CanvasDraw.GetColourU32(
    R: number, G: number, B: number, A: number
): number
```
* Converts RGBA colour channel values into a single 32-bit unsigned integer.
* Each channel must be a number between `0` and `1`.
* The resulting integer stores the channels in RGBA order, with the alpha channel occupying the highest 8 bits.

# Parameters

### R: `number`
* The red channel value, between `0` and `1`.

### G: `number`
* The green channel value, between `0` and `1`.

### B: `number`
* The blue channel value, between `0` and `1`.

### A: `number`
* The alpha channel value, between `0` and `1`.

# Returns

### `number`
* A 32-bit unsigned integer representing the supplied RGBA colour.

# Code Samples

```lua
-- Create a fully opaque red colour.
local Red = CanvasDraw.GetColourU32(1, 0, 0, 1)

-- Set a pixel using the resulting colour value.
Canvas:SetU32(10, 10, Red)
```