> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / SetBuffer

```lua
Canvas:SetBuffer(
    PixelBuffer: buffer,
    X: number?,
    Y: number?,
    BufferWidth: number?,
    BufferHeight: number?
)
```
* Replaces the canvas pixel contents using a buffer containing RGBA pixel data.
* Each pixel must contain four unsigned 8-bit integer values in the order Red, Green, Blue, and Alpha, each ranging from `0` to `255`.
* The buffer must contain exactly `Width × Height × 4` bytes, where `Width` and `Height` refer to the dimensions of the supplied buffer.
* Optionally, you can specify a position and dimensions to copy only a rectangular region of the supplied buffer onto the canvas.
* When using the optional region parameters, portions of the region that extend outside the canvas boundaries are clipped automatically.
* **NOTE:** All four optional parameters (`X`, `Y`, `BufferWidth`, and `BufferHeight`) must be supplied to use regional placement. Otherwise, the entire buffer is copied directly onto the canvas.

# Parameters

### PixelBuffer: `buffer`
* The buffer containing the RGBA pixel data to copy onto the canvas.
* Must contain exactly `BufferWidth × BufferHeight × 4` bytes when using regional placement.
* When copying the entire buffer, its size should match the canvas buffer size.

### X: `number`?
* The horizontal position, in pixels, where the supplied buffer region will be placed.
* Uses the canvas coordinate system.

### Y: `number`?
* The vertical position, in pixels, where the supplied buffer region will be placed.
* Uses the canvas coordinate system.

### BufferWidth: `number`?
* The width of the supplied pixel buffer, measured in pixels.

### BufferHeight: `number`?
* The height of the supplied pixel buffer, measured in pixels.

# Returns

* None.

# Code Samples

```lua
-- Copy the entire contents of another canvas onto this canvas.
local PixelBuffer = OtherCanvas:GetBuffer()

Canvas:SetBuffer(PixelBuffer)
```

```lua
-- Create a buffer for a 64x64 RGBA image.
local Width, Height = 64, 64
local PixelBuffer = buffer.create(Width * Height * 4)

-- Generate a checkerboard pattern.
for Y = 0, Height - 1 do
    for X = 0, Width - 1 do
        local Index = (Y * Width + X) * 4

        local IsWhite = (math.floor(X / 8) + math.floor(Y / 8)) % 2 == 0

        local Colour = IsWhite and 255 or 0

        buffer.writeu8(PixelBuffer, Index, Colour)
        buffer.writeu8(PixelBuffer, Index + 1, Colour)
        buffer.writeu8(PixelBuffer, Index + 2, Colour)
        buffer.writeu8(PixelBuffer, Index + 3, 255)
    end
end

-- Place the checkerboard onto the canvas at position (20, 20).
Canvas:SetBuffer(PixelBuffer, 20, 20, Width, Height)
```