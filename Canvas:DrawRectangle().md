> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / DrawRectangle

```lua
Canvas:DrawRectangle(
    PointA: Vector2,
    PointB: Vector2,
    Colour: Color3,
    Alpha: number?,
    Fill: boolean?
)
```

* Draws a rectangle between two points on the canvas.
* `PointA` represents the top-left corner, while `PointB` represents the bottom-right corner.
* Supports both filled and outlined rectangles.
* The optional `Alpha` parameter controls the transparency of the rectangle.
* `Fill` defaults to `true` when omitted.

# Parameters

### PointA: `Vector2`
* The top-left position of the rectangle.

### PointB: `Vector2`
* The bottom-right position of the rectangle.

### Colour: `Color3`
* The colour of the rectangle.

### Alpha: `number`?
* The transparency of the rectangle, between `0` and `1`.
* Defaults to `1` (fully opaque).

### Fill: `boolean`?
* Determines whether the rectangle is filled or outlined.
* Defaults to `true`.
* Set to `false` to draw only the rectangle's border.

# Returns

* None.

# Code Samples

```lua
-- Draw a filled rectangle.
Canvas:DrawRectangle(
    Vector2.new(20, 20),
    Vector2.new(120, 80),
    Color3.fromRGB(255, 80, 80)
)

-- Draw an outlined rectangle.
Canvas:DrawRectangle(
    Vector2.new(140, 20),
    Vector2.new(240, 80),
    Color3.fromRGB(80, 180, 255),
    1,
    false
)

-- Draw a semi-transparent rectangle.
Canvas:DrawRectangle(
    Vector2.new(20, 100),
    Vector2.new(120, 160),
    Color3.fromRGB(120, 255, 120),
    0.5
)

-- Draw nested rectangles.
for Size = 20, 100, 20 do
    Canvas:DrawRectangle(
        Vector2.new(300 - Size, 150 - Size),
        Vector2.new(300 + Size, 150 + Size),
        Color3.fromRGB(255, 200, 80),
        1,
        false
    )
end
```