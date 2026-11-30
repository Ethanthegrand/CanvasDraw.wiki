> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / DrawDistortedImage

```lua
Canvas:DrawDistortedImage(
    PointA: Vector2,
    PointB: Vector2,
    PointC: Vector2,
    PointD: Vector2,
    ImageData: ImageData,
    PerspectiveCorrection: boolean?,
    Brightness: number?
)
```

* Draws a textured four-point quad using the supplied [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata).
* Each point represents a corner of the image, allowing it to be dynamically scaled, rotated, stretched, skewed or warped.
* Useful for 2D image transformations and simple 3D rendering. Ensure your 4 points are in a clockwise order, otherwise unwanted distortion may occur.
* Supports transparency, but does not perform alpha blending.
* Uses two textured triangles to render the quad.
* Enable `PerspectiveCorrection` to automatically calculate perspective depth values from the four corner positions, eliminating texture distortion for 3D rendering.
* Optional `Brightness` adjusts the brightness of the rendered image. Useful for simple shading in 3D projects. Defaults to `1`.

# Parameters

### PointA: `Vector2`
* The top-left corner position of the image on the canvas.

### PointB: `Vector2`
* The top-right corner position of the image on the canvas.

### PointC: `Vector2`
* The bottom-right corner position of the image on the canvas.

### PointD: `Vector2`
* The bottom-left corner position of the image on the canvas.

### ImageData: [`ImageData`](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata)
* The image to be drawn.

### PerspectiveCorrection: `boolean?`
* Enables automatic perspective correction by calculating depth values from the four corner positions. Defaults to `false`.

### Brightness: `number?`
* The brightness multiplier applied to the image. Defaults to `1`.

# Returns

* None.

# Code Samples

### Drawing a distorted image

```lua
Canvas:DrawDistortedImage(
    Vector2.new(50, 50),
    Vector2.new(200, 75),
    Vector2.new(225, 200),
    Vector2.new(25, 175),
    ImageData
)
```

### Enabling perspective correction

```lua
Canvas:DrawDistortedImage(
    Vector2.new(50, 50),
    Vector2.new(250, 100),
    Vector2.new(200, 250),
    Vector2.new(100, 180),
    ImageData,
    true
)
```

### Adjusting brightness

```lua
Canvas:DrawDistortedImage(
    Vector2.new(50, 50),
    Vector2.new(200, 50),
    Vector2.new(200, 200),
    Vector2.new(50, 200),
    ImageData,
    false,
    0.5
)
```