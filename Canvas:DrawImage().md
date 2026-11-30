> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / DrawImage

```lua
Canvas:DrawImage(
    ImageData: ImageData,
    Point: Vector2?,
    Scale: Vector2?,
    TransparencyBlending: boolean?
)
```

* Draws an [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) object onto the canvas at the specified position.
* Supports optional horizontal and vertical scaling through the `Scale` parameter.
* The image is automatically clipped when it extends beyond the canvas boundaries.
* Set `TransparencyBlending` to `true` to process the image's alpha channel when drawing.
* When transparency blending is enabled, the canvas's `AlphaBlendingMode` property determines how partially transparent pixels interact with the existing canvas contents.
* When transparency blending is disabled, the image's pixel data is copied directly, including its alpha channel.
* Drawing an unscaled image is considerably faster than drawing a scaled image.
* A scale value of `1` preserves the original image dimensions. Values greater than `1` enlarge the image, while values between `0` and `1` shrink it.
* Images are not drawn when either scale component is zero or negative.

# Parameters

### ImageData: [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
* The ImageData to draw onto the canvas.

### Point: `Vector2`?
* The top-left position where the image will be drawn.
* Defaults to `Vector2.new(1, 1)`.

### Scale: `Vector2`?
* The horizontal and vertical scaling factors.
* Defaults to `Vector2.new(1, 1)`, preserving the original image dimensions.

### TransparencyBlending: `boolean`?
* Determines whether the image's alpha channel is used for transparency blending.
* Defaults to `false`.
* When enabled, the current `AlphaBlendingMode` determines how transparent pixels are composited with the canvas.

# Returns

* None.

# Code Samples

```lua
-- Draw an image at its original resolution.
Canvas:DrawImage(
    ImageData,
    Vector2.new(20, 20)
)

-- Draw a larger version of the image.
Canvas:DrawImage(
    ImageData,
    Vector2.new(150, 20),
    Vector2.new(2, 2)
)

-- Draw a smaller version with transparency blending enabled.
Canvas:DrawImage(
    ImageData,
    Vector2.new(20, 150),
    Vector2.new(0.5, 0.5),
    true
)

-- Draw several copies of an image at different scales.
for Index = 1, 4 do
    local Scale = Index * 0.5

    Canvas:DrawImage(
        ImageData,
        Vector2.new(20 + (Index - 1) * 100, 250),
        Vector2.new(Scale, Scale),
        true
    )
end
```