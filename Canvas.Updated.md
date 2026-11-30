> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / Updated

> [!WARNING]
> **Deprecated:** This method is deprecated and shouldn't be used for new work. Use [`Canvas.OnRendered`](https://github.com/Ethanthegrand/CanvasDraw/wiki/CanvasDraw.OnRendered) instead.

```lua
Canvas.Updated: RBXScriptSignal [READ ONLY]
```

* A reference to `RunService.Heartbeat`.
* Fires every frame after the engine's physics simulation has completed.

# Code Samples

```lua
-- Connect to the Heartbeat event.
Canvas.Updated:Connect(function(DeltaTime)
    -- Runs every frame after physics simulation.
end)
```