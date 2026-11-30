> # [ImageData](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#imagedata) / Flip

```lua
ImageData:Flip(
    Vertical: boolean?
)
```

* Flips the pixel contents of the `ImageData` in place.
* If `Vertical` is `true`, the image is flipped vertically by swapping its top and bottom rows.
* If `Vertical` is `false` or omitted, the image is flipped horizontally by swapping pixels from the left and right sides of each row.
* The image resolution remains unchanged.

# Parameters

### Vertical: `boolean?`
* Determines the direction of the flip.
* `true` flips the image vertically.
* `false` or `nil` flips the image horizontally.

# Returns

* None.