> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / Resize

```lua
Canvas:Resize(NewResolution: Vector2)
```

* Resizes the canvas to the specified resolution.
* **NOTE:** All existing pixel contents are cleared when resizing. If you want to preserve or scale the existing image, you must save and redraw the image after resizing.

# Parameters

### NewResolution: `Vector2`
* The new resolution of the canvas, specified as a `Vector2` containing the desired width and height.
* Both dimensions should be positive integers.

# Returns

* None.