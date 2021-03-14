Textures are images with named frames.

Frames are rectangular areas on a texture. `__BASE` is a special frame that represents the entire texture.

Textures are stored in the Texture Manager, `this.textures` in a scene.

There are three built-in textures: `__DEFAULT` (32 × 32 transparent), `__MISSING` (32 × 32 green slashed box), and `__WHITE` (2 × 2 white). You could even use them if you like:

```js
// Starfield!
this.add.blitter('__WHITE');
```

Texture sources
---------------

A single-image texture has no frames except `__BASE`.

A spritesheet texture has identically sized frames in rows and columns, named numerically.

A texture atlas has frames of any size in any arrangement.



