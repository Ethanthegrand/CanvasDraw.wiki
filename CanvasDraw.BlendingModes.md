> # [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvasdraw) / BlendingModes

```lua
CanvasDraw.BlendingModes: table
```
* A table containing the available blending mode constants for the canvas property `AlphaBlendingMode`.
* These values determine how colours and transparency are applied when drawing or modifying pixels.
* Using blending modes other than `Replace` may result in slower performance due to additional per-pixel blending operations.

### Available Values

| Name | Value | Description |
|---|---:|---|
| `Normal` | `0` | Uses normal alpha blending. |
| `Replace` | `1` | Replaces existing pixel values without blending. This is the default mode. |
| `AddAlpha` | `2` | Uses additive alpha blending. |

# Code Samples

```lua
-- Set the canvas to use normal alpha blending.
Canvas.AlphaBlendingMode = CanvasDraw.BlendingModes.Normal

-- Switch back to the default replacement mode.
Canvas.AlphaBlendingMode = CanvasDraw.BlendingModes.Replace
```