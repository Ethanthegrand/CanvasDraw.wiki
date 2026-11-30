> # [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvasdraw) / GetColourU32FromColor3

```lua
CanvasDraw.GetColourU32FromColor3(
    Colour: Color3, Alpha: number?
): number
```
* Converts a `Color3` value into a single 32-bit unsigned integer representing an RGBA colour.
* An optional alpha value can be supplied. If omitted, the alpha defaults to `1` (fully opaque).

# Parameters

### Colour: `Color3`
* The `Color3` value to convert.
* The red, green, and blue channels are retrieved from this value.

### Alpha: `number`?
* The alpha channel value, between `0` and `1`.
* Defaults to `1` if omitted.

# Returns

### `number`
* A 32-bit unsigned integer representing the resulting RGBA colour.

# Code Samples

```lua
-- Convert a Color3 value into a colour integer.
local Colour = Color3.fromRGB(255, 120, 40)
local ColourU32 = CanvasDraw.GetColourU32FromColor3(Colour)

-- Use the result to set a pixel.
Canvas:SetU32(10, 10, ColourU32)

-- Convert the same colour with 50% transparency.
local TransparentColour = CanvasDraw.GetColourU32FromColor3(Colour, 0.5)
```