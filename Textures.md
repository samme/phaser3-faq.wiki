Textures and texture frames are assigned to game objects (where they are rendered) or drawn onto other textures.

Textures are stored in the Texture Manager, `this.textures` in a scene.

```js
// List all the texture keys
console.log(this.textures.getTextureKeys()); // → ['mummy', 'bat', 'torch', …]
```

There are three built-in textures: `__DEFAULT` (32 × 32 transparent), `__MISSING` (32 × 32 green slashed box), and `__WHITE` (2 × 2 white). You don't need to use them, but you could:

```js
// Starfield!
this.add.blitter('__WHITE');
```

`textures.get()` **always** returns a texture; it will be the "missing" texture if the given texture key is not found. To avoid ambiguity, do

```js
console.log(this.textures.exists('mummy') ? this.textures.get('mummy') : null);
// → Texture { key: 'mummy', … } | null
```

Textures have a key, a first frame name, a list of frames, one or more source images, and zero or more data source images (normal maps). There are two types, Texture and CanvasTexture. RenderTexture is a game object that holds a special texture. 

Frames are rectangular areas on a texture. Frames have a name, position, several dimensions (`realWidth` and `realHeight` are most important), and an optional custom pivot point. The docs call frame names "names" (for atlas textures) and "indexes" (for spritesheet textures) but they are all the same thing. All textures have a special frame, named `__BASE`, that represents the entire texture.

```js
// List the frame names for a texture
console.log(this.textures.get('mummy').getFrameNames()); // → ['0', '1', '2', …]

// Get texture frame dimensions
const { name, realWidth, realHeight } = this.textures.getFrame('mummy', 1);
console.log(name, realWidth, realHeight); // → '1', 37, 45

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

This is the usual way, and the textures are created automatically once the images are downloaded.

- `load.image()` creates a texture with the single frame `__BASE`.
- `load.image()` creates a texture with frames named as integers starting from '0', plus `__BASE`.
- `load.atlas()` creates a texture with frames named in the atlas data, plus `__BASE`.
- `load.multiatlas()` creates the same, with multiple source images

Textures from complete images
-----------------------------

If you already have a complete [image](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement "HTMLImageElement") or [canvas](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement) somehow, you can add it to the Texture Manager directly, e.g.,

```js
this.textures.addSpriteSheet('mummy', sourceImage, frameConfig);
```

The arguments for these methods are similar to those of the `load()` methods.

Blank textures
--------------

The blank textures are CanvasTexture and RenderTexture (actually its `texture`). With both of them, you draw on the `__BASE` frame and then add or clone frames if you need multiple frames.

Canvas Texture
--------------

A Canvas Texture is the only way to do per-pixel modifications.

```js
const texture = this.textures.createCanvas('canvas', width, height);

// Draw another texture frame onto it
texture.drawFrame('texture', 'frame', x, y);

// Or use Canvas 2D
const ctx = texture.getContext();
// …

// Always refresh when finished
texture.refresh();
```

Render Texture
--------------

A Render Texture is actually a game object. If you want to use the texture separately, on a different game object, create the Render Texture off the scene display list and then "save" the texture to access it by key:

```js
const rt = this.make.renderTexture({ width: 100, height: 100 }, false);
const texture = rt.saveTexture('bubbles');
this.add.tileSprite(0, 0, 1000, 1000, 'bubbles');
```

Use the draw methods of the Render Texture:

```js
rt.draw(/*…*/);
// OR
rt.drawFrame(/*…*/);
```

But use the frame methods of the texture:

```js
texture.addFrame(/*…*/);
// OR
texture.cloneFrame(/*…*/);
```
