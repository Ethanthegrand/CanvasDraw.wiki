> # [ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) / GetBuffer

```lua
ImageData:GetBuffer(
    X: number?, Y: number?, BufferWidth: number?, BufferHeight: number?
): buffer
```

* Returns the image's pixel contents as a buffer of RGBA unsigned 8-bit integer values.
* Each colour component ranges from `0` to `255`, with four bytes per pixel in RGBA order.
* If all four optional parameters are provided, only the specified rectangular region is returned.
* If any parameter is omitted, the entire image buffer is returned.
* The returned buffer is a separate copy. Modifying it will not directly modify the original `ImageData`.
* **NOTE:** When requesting a rectangular region, its position and dimensions must fit entirely within the image boundaries. Otherwise, a warning is emitted and `nil` is returned.

# Parameters

### X: `number?`
* The horizontal starting coordinate of the region to retrieve.
* Only used when all four region parameters are provided.

### Y: `number?`
* The vertical starting coordinate of the region to retrieve.
* Only used when all four region parameters are provided.

### BufferWidth: `number?`
* The width of the region to retrieve, in pixels.
* Only used when all four region parameters are provided.

### BufferHeight: `number?`
* The height of the region to retrieve, in pixels.
* Only used when all four region parameters are provided.

# Returns

`buffer`
* A buffer containing the requested pixel data in RGBA order.
* For the entire image, the buffer size is `Width × Height × 4` bytes.
* For a rectangular region, the buffer size is `BufferWidth × BufferHeight × 4` bytes.

# Code Samples

```lua
-- Retrieve the entire image buffer.
local PixelBuffer = ImageData:GetBuffer()

-- Retrieve a 32x32 region starting at (10, 10).
local RegionBuffer = ImageData:GetBuffer(10, 10, 32, 32)

-- Read the first pixel's RGBA components.
local R = buffer.readu8(PixelBuffer, 0)
local G = buffer.readu8(PixelBuffer, 1)
local B = buffer.readu8(PixelBuffer, 2)
local A = buffer.readu8(PixelBuffer, 3)
```