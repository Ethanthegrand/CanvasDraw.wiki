> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / AutoRenderFpsLimit

```lua
Canvas.AutoRenderFpsLimit: number
```
* Sets the maximum rendering frequency when `Canvas.AutoRender` is enabled.
* A value of `0` disables the FPS limit, allowing the canvas to render every frame.
* Defaults to `0` (no limit).

# Code Samples

```lua
-- Limit automatic canvas rendering to 30 FPS.
Canvas.AutoRenderFpsLimit = 30

-- Remove the FPS limit.
Canvas.AutoRenderFpsLimit = 0
```