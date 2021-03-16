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

Textures are created for you when you load images.

`load.image()` makes a texture with exactly one frame, `__BASE`.

`load.spritesheet()` makes a texture with identically sized frames in rows and columns, named numerically, starting at `0`.

`load.atlas()` makes a texture with frames of any size and arrangement. The frame names come from the atlas metadata.

The docs sometimes describe spritesheet frame "indexes" vs. atlas frame "keys", but they are same thing — frame names.

The blank textures are Canvas Texture and Render Texture.



