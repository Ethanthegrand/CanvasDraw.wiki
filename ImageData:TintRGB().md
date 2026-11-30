> # [ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) / TintRGB

```lua
ImageData:TintRGB(
    R: number, G: number, B: number, T: number
)
```

* Tints every pixel in the image towards the specified colour.
* Uses linear interpolation (`Lerp`) between each pixel's original RGB colour and the tint colour.
* The tint amount determines how strongly the specified colour is applied.
* The alpha channel of each pixel is left unchanged.

# Parameters

### R: `number`
* The red component of the tint colour, ranging from `0` to `1`.

### G: `number`
* The green component of the tint colour, ranging from `0` to `1`.

### B: `number`
* The blue component of the tint colour, ranging from `0` to `1`.

### T: `number`
* The tint strength, ranging from `0` to `1`.
* `0` leaves the image unchanged, while `1` completely replaces the RGB colours with the tint colour.

# Returns

* None.

# Code Samples

```lua
-- Apply a subtle red tint.
ImageData:TintRGB(1, 0, 0, 0.25)

-- Apply a strong blue tint.
ImageData:TintRGB(0, 0, 1, 0.8)

-- Completely tint the image green.
ImageData:TintRGB(0, 1, 0, 1)
```