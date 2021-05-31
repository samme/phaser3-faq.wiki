Cameras display the game objects in a scene. You create or access them from the scene camera manager, `this.cameras`. By default there is one camera, which you can use from `this.cameras.main` or `this.cameras.cameras[0]`.

```js
this.cameras.main === this.cameras.cameras[0]; // → true
```

`main` is just a shortcut to the first camera or any other camera you assign. It behaves the same as any other camera.

`this.cameras.default` is a non-rendering camera that represents a camera's default state (not resized or transformed).

The camera `viewport` is its "window" or visible area on the game canvas. `x` (left), `y` (top), `width`, `height`, `centerX`, `centerY`, `setSize()`, and `setViewport()` all refer to the viewport. By default the viewport is

    { x: 0, y: 0, width: this.scale.width, height: this.scale.height }

The camera `worldView` is the area of the game world it can "see", based on its scroll, rotation, and zoom, in game world coordinates. `midPoint` and `worldView`, `displayWidth`, and `displayHeight` refer to this view area. `midPoint` and `worldView` are updated **only** after the first scene render. If you never scroll, zoom, or rotate a camera then its world view is identical to its viewport.

`scrollX`, `scrollY`, and `setScroll()` modify the camera scroll coordinates, relative to (0, 0), the top-left. `centerOn()` and `pan()` scroll the center of the camera's world view, so they are a more natural choice for many cases. Scroll coordinates are unzoomed.

Cameras are recreated each time the scene starts.