A texture is an image (or sometimes multiple images). A texture frame is a rectangular area on a texture.

You assign texture frames to game objects or draw texture frames onto other textures.

Textures are stored in the Texture Manager, `this.textures` in a scene.

```js
// List all the texture keys
console.log(this.textures.getTextureKeys()); // → ['mummy', 'bat', 'torch', …]
```

There are three built-in textures: `__DEFAULT` (32 × 32 transparent), `__MISSING` (32 × 32 green slashed box), and `__WHITE` (2 × 2 white).

`textures.get()` **always** returns a texture; it will be the `__MISSING` texture if the given texture key is not found. To avoid ambiguity, use `textures.exists()` first:

```js
console.log(this.textures.exists('mummy') ? this.textures.get('mummy') : null);
// → Texture { key: 'mummy', … } | null
```

**Textures** have a key, a first frame name, a list of frames, one or more source images, and zero or more data source images (normal maps). There are two texture classes, Texture and CanvasTexture. RenderTexture is a game object class that holds a CanvasTexture and a special FrameBuffer for WebGL rendering. 

**Frames** are rectangular areas on a texture. Frames have a name, position, several dimensions (`realWidth` and `realHeight` are most important), and an optional custom pivot point. The docs call frame names "names" (for atlas textures) and "indexes" (for spritesheet textures) but they are all the same thing. All textures have a special frame, named `__BASE`, that represents the entire texture.

You can add frames to any texture, but in practice you will probably do this only when creating "blank" textures (see below).

```js
// List the frame names for a texture
console.log(this.textures.get('mummy').getFrameNames()); // → ['0', '1', '2', …]

// Get texture frame dimensions
const { name, realWidth, realHeight } = this.textures.getFrame('mummy', 1);
console.log(name, realWidth, realHeight); // → 1, 37, 45

// Show the entire texture on a game object
this.add.image(0, 0, 'mummy', '__BASE');
```

A game object holds its current texture and frame in `texture` and `frame`:

```js
const mummy = this.add.sprite(0, 0, 'mummy', 1);

mummy.texture === this.textures.get('mummy'); // → true
mummy.frame === this.textures.getFrame('mummy', 1); // → true
```

You can set each texture's filter mode:

```js
// Nearest-neighbor filter (pixelated)
this.textures.get('mummy').setFilterMode(Phaser.Textures.FilterMode.NEAREST);

// Linear filter (antialiased)
this.textures.get('mummy').setFilterMode(Phaser.Textures.FilterMode.LINEAR);
```

Textures from loaded images
---------------------------

Usually you won't be creating textures directly. Phaser creates textures for you when you load images.

- `load.image()` creates a texture with the single frame `__BASE`.
- `load.spritesheet()` creates a texture with frames named as integers starting from `0`, plus `__BASE`.
- `load.atlas()` creates a texture with frames named in the atlas data, plus `__BASE`.
- `load.multiatlas()` creates the same, with multiple source images

In Phaser terms a "spritesheet" has uniform cells in rows or columns and an "atlas" has frames in any size and position.

With `load.spritesheet()` you pass the frame data directly, but with `load.atlas()` you usually load the frame from a second file. Phaser can load atlases created by Texture Packer (any "Phaser 3" format) or Unity.

Textures from complete images
-----------------------------

If you already have a complete [image](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement "HTMLImageElement") or [canvas](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement) somehow, you can add it to the Texture Manager directly, e.g.,

```js
this.textures.addSpriteSheet('mummy', sourceImage, frameConfig);
```

The arguments for these methods are similar to those of the `load()` methods.

You can also duplicate a texture this way:

```js
this.textures.addImage('nileCopy', this.textures.get('nile').getSourceImage());
```

Blank textures
--------------

The blank textures are CanvasTexture and RenderTexture (actually its `texture`). With both of them, you can add or clone frames if you need multiple frames.

Canvas Texture
--------------

A Canvas Texture is the only way to do per-pixel modifications.

```js
const texture = this.textures.createCanvas('canvas', width, height);

// Draw another texture frame onto it
texture.drawFrame('texture', 'frame', x, y);

// Or use the Canvas 2D methods
const ctx = texture.getContext();
// …
// then refresh (in WebGL mode)
texture.refresh();
```

Render Texture
--------------

A Render Texture is actually a game object (like Sprite) holding a Canvas Texture and rendering with a FrameBuffer (in WebGL mode).

If you want to use the texture separately, create the Render Texture off the scene display list:

    const rt = this.make.renderTexture({ width: 100, height: 100 }, false);

and then "save" the texture to access it by key:

    const texture = rt.saveTexture('bubbles');

then you can use the texture by the saved key:

    this.add.tileSprite(0, 0, 1000, 1000, 'bubbles');

If you're not so concerned with the key you can read the texture directly off the game object:

    const { texture } = rt;
    
    this.add.tileSprite(0, 0, 1000, 1000, textures);

The tricky part with Render Texture is you must remember to use the drawing methods of the Render Texture:

```js
rt.draw(/*…*/);
// OR
rt.drawFrame(/*…*/);

// WRONG:
rt.texture.drawFrame(/*…*/);
```

But use the frame methods of the texture:

```js
texture.add(/*…*/);
// OR
texture.cloneFrame(/*…*/);
```
