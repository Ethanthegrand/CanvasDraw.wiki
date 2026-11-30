> # [ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) / ImageBuffer

```lua
ImageData.ImageBuffer: buffer
```

* The buffer containing the image's raw pixel data.
* Pixel data is stored in RGBA order, with four unsigned 8-bit integer values per pixel (`R`, `G`, `B`, `A`).
* Each colour component ranges from `0` to `255`.
* The buffer can be read or modified directly to access or change the image's pixel contents.

# Code Samples

```lua
-- Read the red colour components of the first pixel.
local R = buffer.readu8(ImageData.ImageBuffer, 0)

-- Change the first pixel's red channel 255.
buffer.writeu8(ImageData.ImageBuffer, 0, 255)
```