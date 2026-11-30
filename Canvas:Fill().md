> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / Fill

```lua
Canvas:Fill(
    Colour: Color3, Alpha: number?
)
```
* Fills the entire canvas with the specified colour.
* An optional alpha value can be supplied to control the transparency of the fill.
* The alpha value defaults to `1` (fully opaque).

# Parameters

### Colour: `Color3`
* The `Color3` colour to fill the canvas with.

### Alpha: `number`?
* The transparency value of the fill, between `0` and `1`.
* Defaults to `1` if omitted.

# Returns

* None.

# Code Samples

```lua
-- Fill the canvas with a dark grey background.
Canvas:Fill(Color3.fromRGB(35, 35, 35))

-- Draw a semi-transparent blue circle over the background.
Canvas:DrawCircle(
    Vector2.new(Canvas.CurrentResX / 2, Canvas.CurrentResY / 2),
    40,
    Color3.fromRGB(0, 120, 255),
    0.5,
    true
)

-- Fill the canvas with a semi-transparent white colour.
Canvas:Fill(Color3.new(1, 1, 1), 0.25)
```