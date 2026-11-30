> # [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvasdraw) / LineTypes

```lua
CanvasDraw.LineTypes: table [READ ONLY]
```

* A table containing the available line types used by [`Canvas:DrawLine()`](https://github.com/Ethanthegrand/CanvasDraw/wiki/Canvas:DrawLine()).
* These values determine the shape of the line endpoints.
* The default line type is `Circle`.

### Values

| Name | Value | Description |
|---|---:|---|
| `Flat` | `0` | A line with no end caps. |
| `Circle` | `1` | Aline with round end caps. |
| `Square` | `2` | A line with square/box end caps. |
# Code Samples

```lua
-- Draw a line with flat endpoints.
Canvas:DrawLine(PointA, PointB, Colour, 6, CanvasDraw.LineTypes.Flat)
```