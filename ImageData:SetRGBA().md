> # [ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) / SetRGBA

```lua
ImageData:SetRGBA(
    X: number, Y: number, R: number, G: number, B: number, A: number
)
```

* Sets the colour of a pixel at the specified coordinates in the image.
* The colour is specified using separate red, green, blue, and alpha components.
* Each colour component is expected to be in the range `0–1`.

# Parameters

### X: `number`
* The horizontal pixel coordinate.

### Y: `number`
* The vertical pixel coordinate.

### R: `number`
* The red component of the pixel colour, ranging from `0` to `1`.

### G: `number`
* The green component of the pixel colour, ranging from `0` to `1`.

### B: `number`
* The blue component of the pixel colour, ranging from `0` to `1`.

### A: `number`
* The alpha component of the pixel colour, ranging from `0` to `1`.

# Returns

* None.

# Code Samples

```lua
-- Set a pixel to opaque red.
ImageData:SetRGBA(10, 10, 1, 0, 0, 1)

-- Set a pixel to semi-transparent blue.
ImageData:SetRGBA(20, 20, 0, 0, 1, 0.5)
```