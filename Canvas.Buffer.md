> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / Buffer

```lua
Canvas.Buffer: buffer
```
* The internal buffer object that stores the current pixel contents of the canvas.
* Stores pixel data in RGBA format, with four bytes per pixel.
* Each pixel occupies four consecutive bytes in the order Red, Green, Blue, and Alpha.
* Directly modifying this buffer allows you to perform bulk pixel operations without repeatedly calling individual canvas drawing methods.
* Changes made to the buffer can be displayed by calling `Canvas:Render()` when automatic rendering is disabled.

# Code Samples

```lua
-- Generate a horizontal red-to-blue gradient by directly
-- modifying the canvas pixel buffer.

Canvas.AutoRender = false

local Buffer = Canvas.Buffer
local Width = Canvas.CurrentResX
local Height = Canvas.CurrentResY

for Y = 0, Height - 1 do
    for X = 0, Width - 1 do
        local Index = (Y * Width + X) * 4

        local T = X / (Width - 1)

        buffer.writeu8(Buffer, Index, 255 * (1 - T)) -- Red
        buffer.writeu8(Buffer, Index + 1, 0) -- Green
        buffer.writeu8(Buffer, Index + 2, 255 * T) -- Blue
        buffer.writeu8(Buffer, Index + 3, 255) -- Alpha
    end
end

-- Update the displayed canvas.
Canvas:Render()
```