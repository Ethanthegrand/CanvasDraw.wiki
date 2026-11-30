> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / OnRendered

```lua
Canvas.OnRendered(DeltaTime: number)
```
* An event that fires whenever the canvas is rendered automatically.
* The `DeltaTime` argument represents the time elapsed since the previous render, in seconds.
* The `Canvas.AutoRenderFpsLimit` property affects how frequently this event fires.
* This event will not fire if `Canvas.AutoRender` is set to `false`, as rendering must then be performed manually using `Canvas:Render()`.
* **NOTE:** This event will not exist or function if the canvas was created with its parent set to `nil`.

# Parameters

### DeltaTime: `number`
* The elapsed time, in seconds, since the previous automatic render.

# Code Samples

```lua
-- Track the time between automatic canvas renders.
Canvas.OnRendered:Connect(function(DeltaTime)
    print("Canvas rendered! Delta time:", DeltaTime)
end)
```