> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / SetRGBA

```lua
Canvas:SetRGBA(
    X: number, Y: number,
    R: number, G: number, B: number, A: number
)
```
* Sets the RGBA colour of an individual pixel on the canvas.
* Each colour channel accepts a value between `0` and `1`.
* The supplied coordinates determine which pixel is modified.
* Directly replaces the pixel's existing RGBA value in the canvas buffer.

# Parameters

### X: `number`
* The horizontal position of the pixel on the canvas.

### Y: `number`
* The vertical position of the pixel on the canvas.

### R: `number`
* The red channel value, between `0` and `1`.

### G: `number`
* The green channel value, between `0` and `1`.

### B: `number`
* The blue channel value, between `0` and `1`.

### A: `number`
* The alpha channel value, between `0` and `1`.

# Returns

* None.

# Code Samples

```lua
-- Generate a 2D colour gradient across the entire canvas.
local Width = Canvas.CurrentResX
local Height = Canvas.CurrentResY

for Y = 1, Height do
    for X = 1, Width do
        -- Horizontal interpolation from red to blue.
        local Horizontal = (X - 1) / math.max(Width - 1, 1)

        -- Vertical brightness interpolation.
        local Vertical = (Y - 1) / math.max(Height - 1, 1)

        local R = 1 - Horizontal
        local G = 0
        local B = Horizontal

        -- Darken the colour towards the top of the canvas.
        R *= Vertical
        G *= Vertical
        B *= Vertical

        Canvas:SetRGBA(X, Y, R, G, B, 1)
    end
end
```