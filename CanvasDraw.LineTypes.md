> # CanvasDraw / LineTypes

```lua
CanvasDraw.LineTypes: table [READ ONLY]
```

* A table containing the available line end-cap types used by `Canvas:DrawLine()`.
* These values determine the shape of the line endpoints.
* The default line type is `Circle`.

# Values

### `Flat = 0`
* A normal line with no end caps.

### `Circle = 1`
* Uses a line with round ends.
* This is the default line type.

### `Square = 2`
* Uses a square-shaped line.

# Code Samples

```lua
-- Draw a line with flat endpoints.
Canvas:DrawLine(PointA, PointB, Colour, 1, CanvasDraw.LineTypes.Flat)
```