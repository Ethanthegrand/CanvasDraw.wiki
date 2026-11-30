> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / FillRGBA

```lua
Canvas:FillRGBA(
    R: number, G: number, B: number, A: number?
)
```
* Replaces every pixel on the canvas with the specified RGBA colour.
* Each colour channel accepts a value between `0` and `1`.
* The alpha channel is optional and defaults to `1` (fully opaque).
* Unlike drawing individual shapes or pixels, this method fills the entire canvas in one operation.

# Parameters

### R: `number`
* The red channel value, between `0` and `1`.

### G: `number`
* The green channel value, between `0` and `1`.

### B: `number`
* The blue channel value, between `0` and `1`.

### A: `number`?
* The alpha channel value, between `0` and `1`.
* Defaults to `1` if omitted.

# Returns

* None.

# Code Samples

```lua
-- Fill the entire canvas with a dark blue background.
Canvas:FillRGBA(0.05, 0.08, 0.2, 1)

-- Draw a semi-transparent red circle over the background.
Canvas:DrawCircle(
    Vector2.new(Canvas.CurrentResX / 2, Canvas.CurrentResY / 2),
    40,
    Color3.new(1, 0, 0),
    0.5,
    true
)

-- Fill the canvas with a fully transparent colour.
Canvas:FillRGBA(0, 0, 0, 0)
```