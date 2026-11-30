> # [CanvasDraw](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvasdraw) / Fonts

```lua
CanvasDraw.Fonts: table
```
* A table containing the available font identifiers for the `Canvas:DrawText()` method.
* Each entry maps a font name to its corresponding string identifier.
* These identifiers can be supplied to the `FontName` parameter of `DrawText()`.

### Available Values

| Name | Value |
|---|---|
| `3x6` | `"3x6"` |
| `Atari` | `"Atari"` |
| `Codepage` | `"Codepage"` |
| `CodepageLarge` | `"CodepageLarge"` |
| `GrandCD` | `"GrandCD"` |
| `Monogram` | `"Monogram"` |
| `Round` | `"Round"` |

# Code Samples

```lua
-- Draw text using the Atari font.
Canvas:DrawText(
    "Hello, World!",
    Vector2.new(10, 10),
    Color3.new(1, 1, 1),
    CanvasDraw.Fonts.Atari
)

-- Draw text using the Monogram font.
Canvas:DrawText(
    "CanvasDraw",
    Vector2.new(10, 30),
    Color3.new(1, 1, 1),
    CanvasDraw.Fonts.Monogram
)
```