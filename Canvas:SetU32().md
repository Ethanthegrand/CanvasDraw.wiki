> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / SetU32

```lua
Canvas:SetU32(
    X: number, Y: number, ColourU32: number
)
```
* Sets the colour of an individual pixel on the canvas using a packed 32-bit unsigned integer.
* The colour value must represent an RGBA colour, with each channel occupying 8 bits.
* Unlike `Canvas:SetRGBA()`, this method accepts a single packed colour value rather than four separate channel values.
* Directly replaces the pixel's existing value in the internal canvas buffer.

# Parameters

### X: `number`
* The horizontal position of the pixel on the canvas.

### Y: `number`
* The vertical position of the pixel on the canvas.

### ColourU32: `number`
* The packed 32-bit unsigned integer representing the RGBA colour.
* Can be generated using `CanvasDraw.GetColourU32()` or `CanvasDraw.GetColourU32FromColor3()`.

# Returns

* None.

# Code Samples

```lua
-- Generate a packed colour value.
local Red = CanvasDraw.GetColourU32(1, 0, 0, 1)
local Blue = CanvasDraw.GetColourU32(0, 0, 1, 1)

-- Draw a red and blue checkerboard pattern.
for Y = 1, Canvas.CurrentResY do
    for X = 1, Canvas.CurrentResX do
        local IsRed = (math.floor(X / 8) + math.floor(Y / 8)) % 2 == 0

        Canvas:SetU32(X, Y, IsRed and Red or Blue)
    end
end
```