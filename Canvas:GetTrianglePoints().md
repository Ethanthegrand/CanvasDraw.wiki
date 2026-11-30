> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / GetTrianglePoints

```lua
Canvas:GetTrianglePoints(
    PointA: Vector2, PointB: Vector2, PointC: Vector2, Fill: boolean?
): {vector}
```

* Returns an array of canvas pixel positions covered by a triangle.
* Supports both filled triangles and triangle outlines.
* Pixel coordinates are rounded up when processing the input vertices.
* Points outside the canvas boundaries are excluded.
* When `Fill` is `false`, the returned points represent the three edges of the triangle.

# Parameters

### PointA: `Vector2`
* The position of the first triangle vertex.

### PointB: `Vector2`
* The position of the second triangle vertex.

### PointC: `Vector2`
* The position of the third triangle vertex.

### Fill: `boolean?`
* Determines whether the returned points represent a filled triangle or its outline.
* Defaults to `true`.

# Returns

`{vector}`
* An array of `vector` positions representing the pixels covered by the triangle.

# Code Samples

```lua
-- Get all pixel positions inside a filled triangle.
local Points = Canvas:GetTrianglePoints(
    Vector2.new(50, 50),
    Vector2.new(150, 50),
    Vector2.new(100, 150)
)

-- Draw each returned point.
for _, Point in ipairs(Points) do
    Canvas:SetRGBA(Point.X, Point.Y, 255, 0, 0, 255)
end
```

```lua
-- Get only the outline points of a triangle.
local OutlinePoints = Canvas:GetTrianglePoints(
    Vector2.new(50, 50),
    Vector2.new(150, 50),
    Vector2.new(100, 150),
    false
)

for _, Point in ipairs(OutlinePoints) do
    Canvas:SetRGBA(Point.X, Point.Y, 0, 255, 0, 255)
end
```