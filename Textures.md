Textures are images with frames.

Frames are named rectangular areas on a texture. The docs call frame names "indexes" (for spritesheets) or "keys" (for atlases), but they are the same thing. All textures have a special frame, `__BASE`, that represents the entire texture.

Textures are stored in the Texture Manager, `this.textures` in a scene.

```js
function create() {
  console.log(this.textures.getTextureKeys()); // -> ['mummy', 'bat', 'torch', …]
}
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

Texture sources
---------------

Textures are created for you when you load images.

`load.image()` makes a texture with exactly one frame, `__BASE`.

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

`load.spritesheet()` makes a texture with identically sized frames in rows and columns, named as consecutive integers, starting at `0`.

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

`load.atlas()` makes a texture with frames of any size and arrangement. The frame names come from the atlas metadata.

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

You can add frames to any texture. A single-frame texture can be made to work like a spritesheet or atlas this way.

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

The blank textures are Canvas Textures and Render Textures.

Canvas Texture
--------------

Render Texture
--------------

A Render Texture is actually a game object.

```js
const rt = this.make.renderTexture({ width: 100, height: 100 }, false);
const texture = rt.save('bubbles');
```