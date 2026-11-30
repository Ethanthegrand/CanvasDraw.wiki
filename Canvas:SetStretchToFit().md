> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / SetStretchToFit

```lua
Canvas:SetStretchToFit(
    Enabled: boolean
)
```

* Determines whether the canvas maintains its original aspect ratio or stretches to fill its parent `GuiObject`.
* When `Enabled` is `false`, a `UIAspectRatioConstraint` is added to the canvas image to preserve its original aspect ratio.
* When `Enabled` is `true`, the aspect ratio constraint is removed, allowing the canvas image to stretch to fit its parent.
* **NOTE:** This method is only available when the canvas is parented to a `GuiObject`, such as a `Frame`.

# Parameters

### Enabled: `boolean`
* `true` to stretch the canvas image to fill its parent, ignoring its original aspect ratio.
* `false` to maintain the canvas's original aspect ratio.

# Returns
* None.
