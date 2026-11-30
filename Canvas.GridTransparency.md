> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / GridTransparency

```lua
Canvas.GridTransparency: number
```
* Controls the transparency of the pixel grid overlay displayed over the canvas.
* Accepts values between `0` and `1`, where `0` makes the grid fully visible and `1` makes it fully transparent (hidden).
* Set to `1` to disable or hide the pixel grid overlay.
* The grid overlay is disabled by default.

# Code Samples

```lua
-- Make the pixel grid fully visible.
Canvas.GridTransparency = 0

-- Make the pixel grid partially transparent.
Canvas.GridTransparency = 0.5

-- Hide the pixel grid overlay.
Canvas.GridTransparency = 1
```