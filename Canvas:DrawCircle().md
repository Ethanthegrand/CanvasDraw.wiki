> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / DrawCircle

```lua
Canvas:DrawCircle(
    Point: Vector2,
    Radius: number,
    Colour: Color3,
    Alpha: number?,
    Fill: boolean?
)
```

* Draws a circle at the specified position on the canvas.
* The `Point` represents the centre of the circle, and `Radius` determines its size in pixels.
* Supports both filled circles and outlined circles.
* Filled circles are drawn using horizontal scanlines, while outlined circles use a midpoint circle algorithm.
* Circles are automatically clipped when they extend beyond the canvas boundaries.
* The `AlphaBlendingMode` property determines how the circle's colour and transparency interact with existing canvas pixels.
* `Fill` defaults to `true` when omitted.

# Parameters

### Point: `Vector2`
* The centre position of the circle on the canvas.

### Radius: `number`
* The radius of the circle in pixels.

### Colour: `Color3`
* The colour of the circle.

### Alpha: `number`?
* The transparency of the circle, between `0` and `1`.
* Defaults to `1` (fully opaque).

### Fill: `boolean`?
* Determines whether the circle is filled or outlined.
* Defaults to `true`.
* Set to `false` to draw only the circle's outline.

# Returns

* None.

# Code Samples

```lua
-- Draw a filled circle.
Canvas:DrawCircle(
    Vector2.new(100, 100),
    40,
    Color3.fromRGB(255, 80, 80)
)

-- Draw an outlined circle.
Canvas:DrawCircle(
    Vector2.new(200, 100),
    40,
    Color3.fromRGB(80, 180, 255),
    1,
    false
)

-- Draw a semi-transparent filled circle.
Canvas:DrawCircle(
    Vector2.new(150, 180),
    50,
    Color3.fromRGB(120, 255, 120),
    0.5,
    true
)

-- Draw overlapping circles with different sizes.
for Radius = 10, 60, 10 do
    Canvas:DrawCircle(
        Vector2.new(300, 150),
        Radius,
        Color3.fromRGB(255, 200, 80),
        1,
        false
    )
end
```