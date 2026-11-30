> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / GetRGBA

```lua
Canvas:GetRGBA(
    X: number, Y: number
): (number, number, number, number)
```

* Returns the pixel's colour values as four separate numbers, in the order **R, G, B, A**.
* Each channel is normalised to a range of `0` to `1`.

# Parameters

### X: `number`
* The horizontal coordinate of the pixel to retrieve.

### Y: `number`
* The vertical coordinate of the pixel to retrieve.

# Returns

`number, number, number, number`
* The red, green, blue, and alpha values of the specified pixel, respectively.
* Each value is normalised to a range of `0` to `1`.

# Code Samples

```lua
local R, G, B, A = Canvas:GetRGBA(10, 20)

print("Red:", R)
print("Green:", G)
print("Blue:", B)
print("Alpha:", A)
```