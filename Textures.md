**Textures** have a key, a first frame name, a map of frames, one or more source images, and zero or more data source images (normal maps). There are two texture classes, Texture and CanvasTexture. RenderTexture is a game object class that holds a CanvasTexture and a special FrameBuffer for WebGL rendering. 

**Frames** are rectangular areas on a texture. Frames have a name, position, several dimensions (`realWidth` and `realHeight` are most important), and an optional custom pivot point. The docs call frame names "names" (for atlas textures) and "indexes" (for spritesheet textures) but they are all the same thing. All textures have a special frame, named `__BASE`, that represents the entire texture.

You assign texture frames to game objects or draw texture frames onto other textures.

Textures are stored in the Texture Manager, `this.textures` in a scene.

There are three built-in textures: `__DEFAULT` (32 × 32 transparent), `__MISSING` (32 × 32 green slashed box), and `__WHITE` (2 × 2 white).

```js
// List all the texture keys
const keys = this.textures.getTextureKeys(); // → ['mummy', 'bat', 'torch', …]
```

```js
// Get a texture from the manager
const texture = this.textures.exists('mummy') ? this.textures.get('mummy') : null;
```

`textures.get()` **always** returns a texture; it will be the `__MISSING` texture if no such key exists.

```js
// List the frame names for a texture
const frameNames = this.textures.get('mummy').getFrameNames(); // → ['0', '1', '2', …]

// Get texture frame dimensions
const { name, realWidth, realHeight } = this.textures.getFrame('mummy', 1);

// Show the entire texture on a game object
this.add.image(0, 0, 'mummy', '__BASE');
```

A textured game object holds its current texture and frame in `texture` and `frame`:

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

In Phaser terms a "spritesheet" has uniform cells in rows or columns and an "atlas" has frames in any size and position. Phaser can load atlases created by Texture Packer (any "Phaser 3" format) or Unity.

Textures from complete images
-----------------------------

If you already have a complete [image](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement "HTMLImageElement") or [canvas](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement) somehow, you can add it to the Texture Manager directly, e.g.,

```js
this.textures.addSpriteSheet('mummy', sourceImage, frameConfig);
```

You can make a second texture from the same source this way:

```js
this.textures.addImage('nileCopy', this.textures.get('nile').getSourceImage());
```

Adding frames
-------------

You can add frames to any texture, but usually you do this to create extra frames for a Canvas or Render Texture (below).

    texture.add(frameName, sourceIndex, x, y, width, height);

You can use numeric or string frame names. `sourceIndex` is `0` for single-source textures.

With frame objects it seems you have to add them manually:

```js
const aspFrame = this.textures.cloneFrame('asp', 0);
const batTexture = this.textures.get('bat');

batTexture.frames[aspFrame.name] = aspFrame;

batTexture.frameTotal += 1;
```

Canvas Texture
--------------

A Canvas Texture is the only way to do per-pixel modifications.

You can create a blank canvas texture with `createCanvas()`:

    const texture = this.textures.createCanvas('key', width, height);

Or you can use `generate()`, good for small pixel-art:

    const texture = this.textures.generate('key', { data: [/*…*/], palette: Phaser.Create.Palettes.ARNE16 });

Use `drawFrame()` to draw another texture frame onto the Canvas Texture:

    texture.drawFrame('mummy', 1, x, y);

You can use the Canvas 2D API directly:

```js
const ctx = texture.getContext();
// …
// Refresh when finished, in WEBGL rendering
texture.refresh();
```

Render Texture
--------------

A Render Texture is actually a game object (like Sprite) holding a Canvas Texture and rendering with a FrameBuffer (in WEBGL rendering). It also has a `canvas` property but you should leave that alone.

If you want to use the texture separately from the game object, create the Render Texture off the scene display list:

    const rt = this.make.renderTexture({ width: 100, height: 100 }, false);

and then "save" the texture to access it by key:

    const texture = rt.saveTexture('bubbles');

then you can use the texture by the saved key:

    this.add.tileSprite(0, 0, 1000, 1000, 'bubbles');

If you're not so concerned with the key you can read the texture directly off the game object:

    const { texture } = rt;
    
    this.add.tileSprite(0, 0, 1000, 1000, textures);

Render Texture drawing is a lot more sophisticated than Canvas Texture.

Use the drawing methods of the Render Texture itself, **not** its `texture`:

```js
rt.draw(gameObject);

rt.drawFrame(textureKey, frameName, x, y, alpha, tint);

rt.erase(gameObject);
rt.erase(textureFrame);
rt.erase('textureKey');
```

If you're drawing a lot of frames at once you should batch them:

```
rt.beginDraw();
rt.batchDraw(/*…*/); // etc.
rt.batchDrawFrame(/*…*/); // etc.
rt.endDraw();
```

To erase end with `endDraw(true)` instead.
