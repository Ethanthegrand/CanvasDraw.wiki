> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / GetU32

```lua
Canvas:GetU32(X: number, Y: number): number
```

* Returns the pixel's colour value as a single 32-bit unsigned integer.
* The returned value uses the RGBA byte layout, with each colour channel packed into a single number.
* You can use `CanvasDraw.GetRGBAFromColourU32()` or `CanvasDraw.GetRGBFromColourU32()` to extract the individual colour channels.

# Parameters

### X: `number`
* The horizontal coordinate of the pixel to retrieve.

### Y: `number`
* The vertical coordinate of the pixel to retrieve.

# Returns

`number`
* The pixel's packed 32-bit unsigned colour value.

# Code Samples

```lua
local ColourU32 = Canvas:GetU32(10, 20)

-- Extract the individual colour channels.
local R, G, B, A = CanvasDraw.GetRGBAFromColourU32(ColourU32)

print("Red:", R)
print("Green:", G)
print("Blue:", B)
print("Alpha:", A)
```