![Four cameras showing a giant robot](https://labs.phaser.io/screenshots/camera/cameras%20from%20state%20config.png)

Cameras display the game objects in a scene. You create or access them from the scene camera manager, `this.cameras`. By default each scene has one camera, which you can use from `this.cameras.main` or `this.cameras.cameras[0]`.

If you create multiple cameras then `main` is used as the default in some Phaser functions that accept a camera argument. You can assign any camera as main.

`this.cameras.default` is a non-rendering camera that represents a camera's default state (not resized or transformed).

Cameras are recreated each time the scene starts, so don't keep any references to them.

A camera has two distinct coordinate spaces, its **viewport** and **world view**.

| Viewport  | World view                            |
| --------- | ------------------------------------- |
| `x`       | `worldView.x` or `worldView.left`     |
| `y`       | `worldView.y` or `worldView.top`      |
| `width`   | `displayWidth` or `worldView.width`   |
| `height`  | `displayHeight` or `worldView.height` |
| `centerX` | `midPoint.x` or `worldView.centerX`   |
| `centerY` | `midPoint.y` or `worldView.centerY`   |

Viewport
--------

The camera `viewport` is its "window" or visible area on the game canvas. `x` (left), `y` (top), `width`, `height`, `centerX`, `centerY`, `setSize()`, and `setViewport()` all refer to the viewport. By default the camera viewport is identical to the game viewport, i.e.,

    { x: 0, y: 0, width: this.scale.width, height: this.scale.height }

World view
----------

The camera `worldView` is the area of the game world it can "see", based on its scroll, rotation, and zoom, in game world coordinates. `midPoint`, `displayWidth`, and `displayHeight` refer to this view area.

`midPoint` and `worldView` are updated **only** after the first scene render. If you need to use these earlier than that, use

```js
function create () {
  // …
  this.cameras.main.preRender();
}
```

If you never scroll, zoom, or rotate a camera then its world view is identical to its viewport.

Scrolling
---------

`scrollX`, `scrollY` are the camera scroll coordinates, where (0, 0) is the initial scroll position. They represent the distance between the top-left of the camera's world view and its viewport. `setScroll(x, y)` sets `scrollX` and `scrollY` directly.

`centerOn(x, y)` and `pan(x, y)` also scroll the camera, but their arguments target the **center** of the camera world view (`midPoint`), so they are a more natural choice for many cases.

Scroll coordinates are unzoomed.

Culling
-------

- [Cull and hide](https://codepen.io/samme/pen/dyObYYO)

Bounds
------

Camera bounds limit the camera's scroll movement: e.g., if the right edge of the camera meets the right edge of the camera bounds, then the camera will stop scrolling rightward. Camera bounds are in world coordinates. By default there are no bounds, so the camera view can move anywhere.

If the camera world view is smaller than the bounds (e.g. you set them too small or you zoomed the camera out), then only the top and left edges of the bounds take effect.

Follow
------

Camera follow has the camera automatically scroll to keep a game object in view.

The camera deadzone (if set) is an area where the follow target can move (relative to the viewport) without scrolling the camera. The deadzone is always centered on the follow target, in world coordinates.

Effects
-------