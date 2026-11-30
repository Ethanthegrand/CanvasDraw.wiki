> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / FloodFill

```lua
Canvas:FloodFill(
    Point: Vector2, Colour: Color3, Alpha: number?
)
```
* Fills a connected region of pixels with the specified colour, starting from the supplied point.
* Uses a flood fill algorithm similar to the paint bucket tool found in image editing programs such as MS Paint.
* Only pixels matching the original colour of the starting point are filled.
* The fill spreads in four directions: up, right, down, and left. Diagonally adjacent pixels are not considered connected.
* An optional alpha value controls the transparency of the fill and defaults to `1` (fully opaque).
* **NOTE:** This method can be computationally expensive, particularly when filling large regions. Avoid using it for real-time rendering.

# Parameters

### Point: `Vector2`
* The starting position of the flood fill operation.
* The colour of the pixel at this position determines which connected pixels will be filled.
* Points outside the canvas boundaries are ignored.

### Colour: `Color3`
* The colour to apply to the connected region.

### Alpha: `number`?
* The alpha value of the fill, between `0` and `1`.
* Defaults to `1` if omitted.

# Returns

* None.

# Code Samples

```lua
-- Draw a few shapes to create enclosed regions.
Canvas:Fill(Color3.fromRGB(255, 255, 255))

Canvas:DrawRectangle(
    Vector2.new(20, 20),
    Vector2.new(180, 180),
    Color3.fromRGB(0, 0, 0),
    1,
    false
)

Canvas:DrawLine(
    Vector2.new(100, 20),
    Vector2.new(100, 180),
    Color3.fromRGB(0, 0, 0),
    1,
    2
)

-- Fill the left enclosed region with red.
Canvas:FloodFill(
    Vector2.new(60, 60),
    Color3.fromRGB(255, 0, 0)
)

-- Fill the right enclosed region with blue.
Canvas:FloodFill(
    Vector2.new(140, 60),
    Color3.fromRGB(0, 100, 255)
)
```