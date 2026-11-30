> # [ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) / SetBuffer

```lua
ImageData:SetBuffer(
    PixelBuffer: buffer, X: number?, Y: number?, BufferWidth: number?, BufferHeight: number?
)
```

* Sets the image's pixel contents using a buffer of RGBA unsigned 8-bit integer values.
* Each colour component is represented by an integer ranging from `0` to `255`, with four bytes per pixel in RGBA order.
* If all four optional region parameters are provided, the buffer is copied into the image at the specified position and dimensions.
* If any region parameter is omitted, the entire image buffer is replaced with the supplied buffer.
* When copying a rectangular region, pixels that extend beyond the image boundaries are clipped.
* **NOTE:** The buffer size must equal `BufferWidth × BufferHeight × 4` when copying a rectangular region. When replacing the entire image, the buffer must match the image's total buffer size (`Width × Height × 4`).

# Parameters

### PixelBuffer: `buffer`
* The source buffer containing the RGBA pixel data.
* Each pixel must consist of four consecutive unsigned 8-bit integers in RGBA order.

### X: `number?`
* The horizontal position where the buffer region will be placed.
* Only used when all four region parameters are provided.

### Y: `number?`
* The vertical position where the buffer region will be placed.
* Only used when all four region parameters are provided.

### BufferWidth: `number?`
* The width of the source buffer region, in pixels.
* Only used when all four region parameters are provided.

### BufferHeight: `number?`
* The height of the source buffer region, in pixels.
* Only used when all four region parameters are provided.

# Returns
* None.

# Code Samples

```lua
-- Replace the entire image using a buffer.
local PixelBuffer = buffer.create(ImageData.Width * ImageData.Height * 4)

ImageData:SetBuffer(PixelBuffer)

-- Copy a 32x32 pixel region into the image at position (10, 10).
local RegionBuffer = buffer.create(32 * 32 * 4)

ImageData:SetBuffer(RegionBuffer, 10, 10, 32, 32)
```