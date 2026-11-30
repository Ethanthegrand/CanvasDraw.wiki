> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / SetBlur

```lua
Canvas:SetBlur(Enabled: boolean)
```

* Toggles image smoothing on the canvas by changing the `ResampleMode` of its internal `ImageLabel`.
* When enabled, the image uses `Enum.ResamplerMode.Default`, allowing it to appear smoother when scaled.
* When disabled, the image uses `Enum.ResamplerMode.Pixelated`, preserving sharp pixel edges.
* **NOTE:** This method is only available when the canvas is parented to a `GuiObject`, such as a `Frame`. Calling it in other canvas modes will produce a warning.

# Parameters

### Enabled: `boolean`
* `true` to enable image smoothing.
* `false` to use pixelated resampling.

# Returns
* None.