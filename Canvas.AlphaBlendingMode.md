> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / AlphaBlendingMode

```lua
Canvas.AlphaBlendingMode: number
```
* Determines how shapes, images, and other supported drawing methods blend their colours with the existing canvas pixels and transparency.
* This property can be assigned using the values provided by `CanvasDraw.BlendingModes`.
* Defaults to `CanvasDraw.BlendingModes.Replace` (`1`), which replaces existing pixel values without blending.
* **NOTE:** Using blending modes other than `Replace` may result in slower performance due to additional per-pixel blending operations.

# Code Samples

```lua
-- Enable normal alpha blending.
Canvas.AlphaBlendingMode = CanvasDraw.BlendingModes.Normal

-- Draw overlapping semi-transparent circles.
Canvas:DrawCircle(Vector2.new(80, 100), 50, Color3.fromRGB(255, 0, 0), 0.5, true)
Canvas:DrawCircle(Vector2.new(120, 100), 50, Color3.fromRGB(0, 255, 0), 0.5, true)
Canvas:DrawCircle(Vector2.new(100, 140), 50, Color3.fromRGB(0, 0, 255), 0.5, true)

-- Try changing the blending mode to see how the overlapping
-- colours and transparency are affected.
Canvas.AlphaBlendingMode = CanvasDraw.BlendingModes.AddAlpha
```