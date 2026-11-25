> # Canvas / SetClearRGBA

```lua
Canvas:SetClearRGBA(
    R: number, G: number, B: number, A: number
)
```

* Sets the colour used to clear the canvas when calling `Canvas:Clear()`.
* The colour is specified using separate red, green, blue, and alpha components.
* Each component is expected to be in the range `0–1`.
* The clearing colour is stored internally as a packed 32-bit RGBA value and used to fill the canvas buffer when clearing.

# Parameters

### R: `number`
* The red component of the clearing colour, ranging from `0` to `1`.

### G: `number`
* The green component of the clearing colour, ranging from `0` to `1`.

### B: `number`
* The blue component of the clearing colour, ranging from `0` to `1`.

### A: `number`
* The alpha component of the clearing colour, ranging from `0` to `1`.

# Returns
* None

# Code Samples

```lua
-- Set the clearing colour to semi-transparent blue.
Canvas:SetClearRGBA(0, 0, 1, 0.5)

-- Clear the canvas using the newly configured colour.
Canvas:Clear()
```