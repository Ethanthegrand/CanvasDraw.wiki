> # Canvas / DrawPixel

### $\color{#d73a49}{\textbf{DEPRECATED}}$

```lua
Canvas:DrawPixel(
    Point: Vector2, Colour: Color3
): Vector2?
```

* **Deprecated.** Use `Canvas:SetRGBA()` or `Canvas:SetU32()` for new work.
* Draws a single pixel at the specified canvas position using the supplied colour.
* The coordinates are rounded up to the nearest integer.
* Does nothing if the specified position is outside the canvas boundaries.

# Parameters

### Point: `Vector2`
* The position of the pixel to draw.

### Colour: `Color3`
* The colour to apply to the pixel.

# Returns

`Vector2?`
* Returns the original `Point` if the pixel was successfully drawn.
* Returns `nil` if the position is outside the canvas boundaries.