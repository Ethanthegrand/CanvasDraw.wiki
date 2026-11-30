> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / DrawText

```lua
Canvas:DrawText(
    Text: string,
    Point: Vector2,
    Colour: Color3,
    FontName: FontName?,
    Alignment: Enum.HorizontalAlignment?,
    Scale: number?,
    Wrap: boolean?,
    Spacing: number?
)
```

* Draws text onto the canvas using bitmap font rendering.
* Provides pixel-perfect text rendering, making it useful for retro-style graphics, UI elements and debugging.
* Supports multiple lines using newline characters (`\n`).
* Supports horizontal alignment, scaling, automatic wrapping and character spacing.
* Seven built-in fonts are available through `CanvasDraw.Fonts`.

# Parameters

### Text: `string`
* The text to draw. Newline characters (`\n`) create additional lines.

### Point: `Vector2`
* The position at which the text is drawn.

### Colour: `Color3`
* The colour of the text.

### FontName: `FontName?`
* The font to use. Defaults to `"3x6"`.
* Available fonts:
  - `3x6`
  - `Atari`
  - `Codepage`
  - `CodepageLarge`
  - `GrandCD`
  - `Monogram`
  - `Round`

### Alignment: `Enum.HorizontalAlignment?`
* Controls the horizontal alignment of the text relative to `Point`.
* `Left` — Aligns text to the left (default).
* `Center` — Centres each line around the specified position.
* `Right` — Aligns each line to the right of the specified position.

### Scale: `number?`
* The scale multiplier applied to the font. Defaults to `1`.
* The value is rounded to the nearest integer and clamped between `1` and `50`.

### Wrap: `boolean?`
* Enables automatic line wrapping when text reaches the right edge of the canvas. Defaults to `true`.

### Spacing: `number?`
* The additional spacing between characters and lines. Defaults to `0`.

# Returns
* None.

# Code Samples

### Basic text

```lua
Canvas:DrawText(
    "Hello, World!",
    Vector2.new(10, 10),
    Color3.new(1, 1, 1)
)
```

### Using different fonts

```lua
local Fonts = CanvasDraw.Fonts

Canvas:DrawText("3x6 Font", Vector2.new(10, 10), Color3.new(1, 1, 1), Fonts["3x6"])
Canvas:DrawText("Atari Font", Vector2.new(10, 30), Color3.new(1, 0.5, 0), Fonts.Atari)
Canvas:DrawText("Monogram", Vector2.new(10, 50), Color3.new(0, 1, 1), Fonts.Monogram)
```

### Alignment and scaling

```lua
Canvas:DrawText(
    "Centered Text",
    Vector2.new(128, 64),
    Color3.new(1, 1, 1),
    "Atari",
    Enum.HorizontalAlignment.Center,
    2
)
```

### Multiple lines and spacing

```lua
Canvas:DrawText(
    "FPS: 60\nResolution: 256x256\nRendering: Enabled",
    Vector2.new(10, 10),
    Color3.new(0, 1, 0),
    "3x6",
    nil,
    2,
    true,
    2
)
```

### Disabling automatic wrapping

```lua
Canvas:DrawText(
    "This text will not wrap automatically.",
    Vector2.new(10, 10),
    Color3.new(1, 1, 1),
    "Codepage",
    nil,
    1,
    false
)
```