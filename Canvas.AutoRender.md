> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / AutoRender

```lua
Canvas.AutoRender: boolean
```
* Determines whether the canvas automatically updates and renders its pixel contents.
* When set to `true`, the canvas will render automatically every frame.
* When set to `false`, automatic rendering is disabled. You must call `Canvas:Render()` to manually update and render the canvas.
* Use `Canvas.AutoRenderFpsLimit` to limit the automatic rendering frequency.
* Defaults to `true`.

# Code Samples

```lua
-- Disable automatic rendering.
Canvas.AutoRender = false

-- Manually render the canvas after making changes.
Canvas:DrawCircle(Vector2.new(50, 50), 20, Color3.new(1, 0, 0), 1, true)
Canvas:Render()

-- Re-enable automatic rendering.
Canvas.AutoRender = true
```