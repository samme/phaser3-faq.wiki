Textures are images with frames. Frames are named rectangular areas on a texture. The docs call frame names "indexes" (for spritesheets) or "keys" (for atlases), but they are the same thing. All textures have a special frame, `__BASE`, that represents the entire texture.

Textures are stored in the Texture Manager, `this.textures` in a scene.

```js
// List all the texture keys
console.log(this.textures.getTextureKeys()); // -> ['mummy', 'bat', 'torch', …]

// List the frame names for a texture
console.log(this.textures.get('mummy').getFrameNames()); // → [0, 1, 2, …]
```

There are three built-in textures: `__DEFAULT` (32 × 32 transparent), `__MISSING` (32 × 32 green slashed box), and `__WHITE` (2 × 2 white). You don't need to use them, but you could:

```js
// Starfield!
this.add.blitter('__WHITE');
```

A game object holds its current texture and frame in `texture` and `frame`:

```js
const mummy = this.add.sprite(0, 0, 'mummy', 1);

mummy.texture === this.textures.get('mummy'); // → true
mummy.frame === this.textures.get('mummy').get(1); // → true
```

You can set each texture's filter mode:

```js
// Nearest-neighbor filter (pixelated)
this.textures.get('mummy').setFilterMode(Phaser.Textures.FilterMode.NEAREST);

// Linear filter (antialiased)
this.textures.get('mummy').setFilterMode(Phaser.Textures.FilterMode.LINEAR);
```

Texture sources
---------------

Textures are created for you when you load images.

- `load.image()` creates a texture with the single frame `__BASE`.
- `load.image()` creates a texture with frames named as integers starting from 0, plus `__BASE`.
- `load.atlas()` creates a texture with frames named in the atlas data, plus `__BASE`.

The blank textures are Canvas Texture and Render Texture.

You can add frames to any texture, but likely you'll only do this for Canvas Textures or Render Textures.

Canvas Texture
--------------

A Canvas Texture is the only way to do per-pixel modifications.

Render Texture
--------------

In WebGL rendering mode a Render Texture is more performant than a Canvas Texture. It's also better suited for drawing several game objects or textures in different ways.

A Render Texture is actually a game object. If you want to compose a multiframe texture with it, create the game object off the scene display list and then "save" the texture to access it:

```js
const rt = this.make.renderTexture({ width: 100, height: 100 }, false);
const texture = rt.saveTexture('bubbles');

texture.draw(/*…*/);
texture.addFrame(/*…*/);
```

Appendix: TMI
-------------

### Texture from `load.image()`

```js
function preload() {
  this.load.image('image', 'image.png');
}

function create() {
  const texture = this.textures.get('image');

  console.log(texture.frameCount); // -> 1
  console.log(texture.firstFrame); // -> '__BASE'
  console.log(texture.getFrameNames()); // -> []
  console.log(texture.getFrameNames(true)); // -> [ '__BASE' ]
  console.log(texture.get()); // -> Frame { name: '__BASE', … }
}
```

### Texture from `load.spritesheet()`

```js
function preload() {
  this.load.spritesheet('spritesheet', 'spritesheet.png', { frameWidth: 16, frameHeight: 24 });
}

function create() {
  const texture = this.textures.get('spritesheet');

  console.log(texture.frameCount); // -> 6
  console.log(texture.firstFrame); // -> 0
  console.log(texture.getFrameNames()); // -> [0, 1, 2, 3, 4, 5] (6)

  const frame = texture.get(0); // -> Frame { name: 0, … }

  console.log(frame.width, frame.height); // -> 16, 24
}
```

### Texture from `load.atlas()`

```js
function preload() {
  this.load.atlas('atlas', 'atlas.png', 'atlas.json');
}

function create() {
  const texture = this.textures.get('atlas');

  console.log(texture.frameCount); // -> 4
  console.log(texture.firstFrame); // -> 'mummy'
  console.log(texture.getFrameNames()); // -> ['mummy', 'bat', 'snake', 'torch'] (4)

  const frame = texture.get('mummy'); // -> Frame { name: 'mummy', … }

  console.log(frame.width, frame.height); // -> 16, 24
}
```

### Add frames

```js
const texture = this.textures.get('image');

// This is a single-frame texture
console.log(texture.firstFrame); // -> '__BASE'

// Add frames, named like a spritesheet
texture.add(0, 0, 0, 0, 16, 24);
texture.add(1, 0, 16, 0, 16, 24);
texture.add(2, 0, 32, 0, 16, 24);

// Add frames, named like an atlas
texture.add('walk03', 0, 0, 48, 16, 24);
texture.add('walk04', 0, 64, 0, 16, 24);
texture.add('walk05', 0, 80, 0, 16, 24);

// `firstFrame` is the default frame
console.log(texture.firstFrame); // -> 0
```