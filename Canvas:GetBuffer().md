> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / GetBuffer

```lua
Canvas:GetBuffer(
    X: number?, Y: number?, BufferWidth: number?, BufferHeight: number?
): buffer
```

* Returns the canvas pixel data as a `buffer` containing RGBA values.
* Each colour channel is stored as an unsigned 8-bit integer, ranging from `0` to `255`.
* The buffer uses four bytes per pixel, in the order **R, G, B, A**.
* If all parameters are omitted, the entire canvas buffer is returned.
* You can optionally retrieve a rectangular region of the canvas by specifying its position and dimensions.
* The returned buffer is a separate copy of the canvas pixel data. Modifying it will not directly modify the canvas.

# Parameters

### X: `number?`
* The horizontal starting coordinate of the region to retrieve.
* Must be provided together with the other region parameters.

### Y: `number?`
* The vertical starting coordinate of the region to retrieve.
* Must be provided together with the other region parameters.

### BufferWidth: `number?`
* The width of the region to retrieve, in pixels.
* Must be provided together with the other region parameters.

### BufferHeight: `number?`
* The height of the region to retrieve, in pixels.
* Must be provided together with the other region parameters.

# Returns

`buffer`
* A buffer containing the requested pixel data in RGBA format.
* Its size is `BufferWidth * BufferHeight * 4` bytes when retrieving a region, or `Canvas.CurrentResX * Canvas.CurrentResY * 4` bytes when retrieving the entire canvas.

# Code Samples

```lua
-- Retrieve the entire canvas buffer.
local PixelBuffer = Canvas:GetBuffer()

-- Read the RGBA values of the first pixel.
local R = buffer.readu8(PixelBuffer, 0)
local G = buffer.readu8(PixelBuffer, 1)
local B = buffer.readu8(PixelBuffer, 2)
local A = buffer.readu8(PixelBuffer, 3)

print(R, G, B, A)
```

```lua
-- Retrieve a 100x100 region starting at position (50, 50).
local PixelBuffer = Canvas:GetBuffer(50, 50, 100, 100)

-- The returned buffer contains 100 * 100 * 4 bytes.
print(buffer.len(PixelBuffer))
```