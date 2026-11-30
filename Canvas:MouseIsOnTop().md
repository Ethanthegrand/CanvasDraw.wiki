> # [Canvas](https://github.com/Ethanthegrand/CanvasDraw/wiki/API-Reference-and-Documentation#canvas) / MouseIsOnTop

```lua
Canvas:MouseIsOnTop(): boolean
```

* Determines whether the mouse is currently positioned over the canvas GUI element.
* Returns `true` only if the canvas is the topmost GUI element beneath the mouse.
* Returns `false` if the mouse is outside the canvas or another GUI element is layered above it.
* Automatically accounts for the GUI inset when checking the mouse position.
* Useful for determining whether mouse input should interact with the canvas.
* **[CLIENT/PLUGIN ONLY]** Requires the canvas to be parented to a GUI object.

# Returns

`boolean`
* `true` if the canvas is the topmost GUI element beneath the mouse.
* `false` if another GUI element is above the canvas, or the mouse is outside the canvas.

# Code Samples

```lua
-- Only draw when the canvas is the topmost GUI element.
UserInputService.InputBegan:Connect(function(Input, Processed)
    if Input.UserInputType ~= Enum.UserInputType.MouseButton1 then
        return
    end

    if Canvas:MouseIsOnTop() then
        local MousePoint = Canvas:GetMousePoint()

        if MousePoint then
            Canvas:DrawCircle(MousePoint, 5, Color3.new(1, 0, 0))
        end
    end
end)
```

```lua
-- Check whether the canvas is currently receiving mouse interaction.
if Canvas:MouseIsOnTop() then
    print("Mouse is interacting with the canvas.")
else
    print("Mouse is outside the canvas or another GUI is covering it.")
end
```