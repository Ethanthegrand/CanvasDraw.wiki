> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / GetCirclePoints

```lua
Canvas:GetCirclePoints(
    Point: Vector2,
    Radius: number,
    Fill: boolean?
): {vector}
```

* Returns an array of canvas pixel positions covered by a circle.
* Supports both filled circles and circle outlines.
* The centre coordinates and radius are rounded up to the nearest integer.
* Points outside the canvas boundaries are excluded.
* Filled circles are generated row by row, while outlines use the midpoint circle algorithm.

# Parameters

### Point: `Vector2`
* The centre position of the circle.

### Radius: `number`
* The radius of the circle, in pixels.
* Values are rounded up to the nearest integer.

### Fill: `boolean?`
* Determines whether the returned points represent a filled circle or its outline.
* Set to `true` to return the filled area.
* Set to `false` to return only the outline.
* Defaults to `true`.

# Returns

`{vector}`
* An array of `vector` positions representing the pixels covered by the circle.
* Returns an empty array if no pixels fall within the canvas boundaries.

# Code Samples

```lua
-- Get the points of a filled circle.
local Points = Canvas:GetCirclePoints(
    Vector2.new(100, 100),
    40
)

for _, Point in ipairs(Points) do
    Canvas:SetRGBA(Point.X, Point.Y, 255, 0, 0, 255)
end
```

```lua
-- Get only the outline points of a circle.
local Points = Canvas:GetCirclePoints(
    Vector2.new(100, 100),
    40,
    false
)

for _, Point in ipairs(Points) do
    Canvas:SetRGBA(Point.X, Point.Y, 0, 255, 0, 255)
end
```