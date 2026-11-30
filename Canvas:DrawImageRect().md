> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / DrawImageRect

```lua
Canvas:DrawImageRect(
    ImageData: ImageData,
    Point: Vector2,
    RectOffset: Vector2,
    RectSize: Vector2,
    Scale: Vector2?,
    FlipX: boolean?,
    FlipY: boolean?
)
```

* Draws a cropped portion of an [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) object onto the canvas.
* Intended for cropping images and drawing individual sprites from spritesheets.
* `RectOffset` specifies the top-left position of the region to sample from the source image, while `RectSize` specifies the dimensions of that region.
* Both `RectOffset` and `RectSize` are measured in pixels relative to the original image.
* `Scale` controls the horizontal and vertical scaling of the drawn image.
* `FlipX` and `FlipY` allow the selected image region to be flipped horizontally or vertically.
* The image is automatically clipped when it extends beyond the canvas boundaries.
* The `AlphaBlendingMode` property determines how the image's pixels and transparency interact with existing canvas pixels.
* For a faster, simpler alternative without scaling or flipping, consider `Canvas:DrawFastImageRect()`.

# Parameters

### ImageData: [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
* The source image containing the region to draw.

### Point: `Vector2`
* The top-left position where the cropped image will be drawn on the canvas.

### RectOffset: `Vector2`
* The top-left position of the region to sample from the source image, measured in pixels.

### RectSize: `Vector2`
* The width and height of the region to sample from the source image, measured in pixels.

### Scale: `Vector2`?
* The horizontal and vertical scaling factors applied to the source image.
* Defaults to `Vector2.new(1, 1)`.

### FlipX: `boolean`?
* Determines whether the selected image region is flipped horizontally.
* Defaults to `false`.

### FlipY: `boolean`?
* Determines whether the selected image region is flipped vertically.
* Defaults to `false`.

# Returns

* None.

# Code Samples

```lua
-- Draw a 32x32 sprite from the top-left corner of a spritesheet.
Canvas:DrawImageRect(
    SpriteSheet,
    Vector2.new(20, 20),
    Vector2.new(0, 0),
    Vector2.new(32, 32)
)

-- Draw a different sprite from the same spritesheet.
Canvas:DrawImageRect(
    SpriteSheet,
    Vector2.new(60, 20),
    Vector2.new(32, 0),
    Vector2.new(32, 32)
)

-- Draw a sprite at twice its original size.
Canvas:DrawImageRect(
    SpriteSheet,
    Vector2.new(120, 20),
    Vector2.new(0, 0),
    Vector2.new(32, 32),
    Vector2.new(2, 2)
)

-- Draw horizontally and vertically flipped versions.
Canvas:DrawImageRect(
    SpriteSheet,
    Vector2.new(220, 20),
    Vector2.new(0, 0),
    Vector2.new(32, 32),
    Vector2.new(1, 1),
    true,
    false
)

Canvas:DrawImageRect(
    SpriteSheet,
    Vector2.new(260, 20),
    Vector2.new(0, 0),
    Vector2.new(32, 32),
    Vector2.new(1, 1),
    false,
    true
)
```