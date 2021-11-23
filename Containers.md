Containers are display containers for other game objects. 

When you add a child game object to a container, the child's `x` and `y` values don't change, but they become local coordinates, relative to the container's position. At render time the child is transformed into the container's space and drawn there. The local coordinates (0, 0) map onto the container's own `x` and `y`.

Containers are dimensionless, but you can give them an artificial size:

```js
container.setSize(100, 50);
```

These `width` and `height` values are used for input, physics, and camera culling only. Initially they are zero. Containers have a nonconfigurable origin of (0.5, 0.5), used in the same contexts. The `width`, `height`, and origin don't influence child positioning at all.

You can calculate a container's bounds, the smallest rectangle containing all of its children:

```js
const bounds = container.getBounds();
```

Input
-----

As containers are dimensionless, you should either pass a hit area or assign a `width` and `height` first.

Masks
-----

Containers and children can be masked, but the mask source (game object) must be outside any container.

Alternatives to containers
--------------------------

If several game objects are positioned together only once but never moved thereafter, you don't need a container.

If you need to manage only alpha, blend modes, depth, masks, or visibility together (i.e. no transforms), you can use a layer instead.

If you need to translate (shift) a bunch of same-texture images, a Blitter can be used instead.

For a scrolling/zooming "window", an extra camera may be a better choice.





