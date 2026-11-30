> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / GetLinePoints

```lua
Canvas:GetLinePoints(
    PointA: Vector2,
    PointB: Vector2,
    Thickness: number?,
    RoundedCaps: boolean?
): {vector}
```

* Returns an array of `vector` values representing the canvas pixel positions covered by a line.
* Supports both thin and thick lines.
* Thin lines use the Bresenham line algorithm, while thick lines are generated using two filled triangles.
* Input coordinates are rounded up to the nearest integer.
* Points outside the canvas boundaries are excluded.
* Rounded caps can be enabled for thick lines.

# Parameters

### PointA: `Vector2`
* The starting position of the line.

### PointB: `Vector2`
* The ending position of the line.

### Thickness: `number?`
* Determines the thickness of the line, in pixels.
* Values below `1`, or an omitted value, produce a one-pixel-thick line.
* Values of `1` or greater produce a thick line.

### RoundedCaps: `boolean?`
* Determines whether rounded caps are added to both ends of a thick line.
* Set to `true` to add circular caps.
* Set to `false` to leave the ends flat.
* Defaults to `true`.
* Only applies to thick lines.

# Returns

`{vector}`
* An array of Luau `vector` values representing the pixel positions covered by the line.
* Returns an empty array if no pixels fall within the canvas boundaries.

# Code Samples

```lua
-- Get the pixel positions of a thin line.
local Points = Canvas:GetLinePoints(
    Vector2.new(20, 20),
    Vector2.new(200, 100)
)

for _, Point in ipairs(Points) do
    Canvas:SetRGBA(Point.X, Point.Y, 255, 0, 0, 255)
end
```

```lua
-- Get the pixel positions of a thick line with rounded caps.
local Points = Canvas:GetLinePoints(
    Vector2.new(20, 100),
    Vector2.new(200, 100),
    8,
    true
)

for _, Point in ipairs(Points) do
    Canvas:SetRGBA(Point.X, Point.Y, 0, 255, 0, 255)
end
```

```lua
-- Get the pixel positions of a thick line with flat ends.
local Points = Canvas:GetLinePoints(
    Vector2.new(20, 150),
    Vector2.new(200, 150),
    8,
    false
)

for _, Point in ipairs(Points) do
    Canvas:SetRGBA(Point.X, Point.Y, 0, 0, 255, 255)
end
```