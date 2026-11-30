> # [ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) / Tint

```lua
ImageData:Tint(
    Colour: Color3, T: number
)
```

* Tints every pixel in the image towards the specified `Color3` colour.
* Uses linear interpolation (`Lerp`) between each pixel's original RGB colour and the tint colour.
* The tint amount determines how strongly the specified colour is applied.
* The alpha channel of each pixel is left unchanged.

# Parameters

### Colour: `Color3`
* The colour to tint the image with.

### T: `number`
* The tint strength, ranging from `0` to `1`.
* `0` leaves the image unchanged, while `1` completely replaces the RGB colours with the specified tint colour.

# Returns
* None.

# Code Samples

```lua
-- Darken the image by 20%.
ImageData:Tint(Color3.new(0, 0, 0), 0.2)
```