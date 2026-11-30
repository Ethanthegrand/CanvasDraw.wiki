> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / GetRectanglePoints

```lua
Canvas:GetRectanglePoints(
    PointA: Vector2,
    PointB: Vector2,
    Fill: boolean?
): {vector}
```

* Returns an array of `vector` values representing the canvas pixel positions covered by a rectangle.
* Supports both filled rectangles and rectangle outlines.
* The input coordinates are rounded up to the nearest integer.
* Points outside the canvas boundaries are excluded.
* When `Fill` is `false`, the returned points represent all four edges of the rectangle.

# Parameters

### PointA: `Vector2`
* The position of the first corner of the rectangle.

### PointB: `Vector2`
* The position of the opposite corner of the rectangle.

### Fill: `boolean?`
* Determines whether the returned points represent a filled rectangle or its outline.
* Set to `true` to return the filled area.
* Set to `false` to return only the outline.
* Defaults to `true`.

# Returns

`{vector}`
* An array of `vector` values representing the pixel positions covered by the rectangle.
* Returns an empty array if the rectangle does not overlap the canvas boundaries.

# Code Samples

```lua
-- Get the points of a filled rectangle.
local Points = Canvas:GetRectanglePoints(
    Vector2.new(20, 20),
    Vector2.new(150, 100)
)

for _, Point in ipairs(Points) do
    Canvas:SetRGBA(Point.X, Point.Y, 255, 0, 0, 255)
end
```

```lua
-- Get only the outline points of a rectangle.
local Points = Canvas:GetRectanglePoints(
    Vector2.new(20, 20),
    Vector2.new(150, 100),
    false
)

for _, Point in ipairs(Points) do
    Canvas:SetRGBA(Point.X, Point.Y, 0, 255, 0, 255)
end
```