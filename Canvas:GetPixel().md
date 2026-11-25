> # Canvas / GetPixel

### $\color{#d73a49}{\textbf{DEPRECATED}}$

```lua
Canvas:GetPixel(Point: Vector2): Color3?
```

* **Deprecated.** Use `Canvas:GetRGB()` for new work.
* Returns the `Color3` value of the pixel at the specified canvas position.
* The coordinates are rounded to the nearest integer.
* Returns `nil` if the specified position is outside the canvas boundaries.

# Parameters

### Point: `Vector2`
* The position of the pixel to retrieve.

# Returns

`Color3?`
* The colour of the specified pixel.
* Returns `nil` if the position is outside the canvas boundaries.