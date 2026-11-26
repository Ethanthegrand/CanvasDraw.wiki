> # CanvasDraw / LineTypes

```lua
CanvasDraw.LineTypes: table [READ ONLY]
```

* A table containing the available line types used by [`Canvas:DrawLine()`](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:DrawLine()).
* These values determine the shape of the line endpoints.
* The default line type is `Circle`.

### Values

| Name | Value |
|---|---|
| `Flat` | `0` |
| `Circle` | `1` |
| `Square` | `2` |

# Code Samples

```lua
-- Draw a line with flat endpoints.
Canvas:DrawLine(PointA, PointB, Colour, 1, CanvasDraw.LineTypes.Flat)
```