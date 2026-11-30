> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / Render

```lua
Canvas:Render()
```

* Manually updates and renders the canvas, displaying any pixel changes made since the previous render.
* Intended for use when `Canvas.AutoRender` is set to `false`. When automatic rendering is enabled, the canvas is rendered automatically.
* Very handy for situations where the canvas does not need to be updated frequently.
* Fires the `OnRendered` event (if configured), passing the time elapsed since the previous render in seconds.

# Parameters

None.

# Returns

None.

# Code Samples

```lua
-- Disable automatic rendering.
Canvas.AutoRender = false

-- Draw some pixels.
Canvas:SetRGB(10, 10, 255, 0, 0)

-- Manually update the displayed canvas.
Canvas:Render()
```