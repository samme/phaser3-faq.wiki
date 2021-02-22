Game Objects are semipermanent objects you add to a game scene. Most are "sprites" of some sort.

Strategy
--------

- Create and add game objects in the scene's `create()` method, usually
- Toggle a game object's `active` and `visible` properties to enable or disable it
- Destroy a game object to permanently remove it

Game Objects
------------

* Bitmap Text: an image displaying text from a bitmap font
* Blitter: a container for Bobs (simple images). Good for custom particle effects or tile rendering
* Container: a display container for other objects
* DOM Element: a proxy holding an HTML element
* Extern: for external rendering
* Graphics: a boundless drawing surface for primitive shapes
* Group: a logical grouping of other game objects
* Image: an image
* Layer: a visual grouping of other game objects. No transforms
* Mesh: a display of textured vertices
* Particle Emitter: a stream of particles at a location
* Particle Emitter Manager: a source of and container for particle emitters
* Path Follower: a Sprite that follows a Path
* Point Light: a spotlight effect
* Render Texture: an image holding a modifiable texture. Good for persistent effects (decals, stamps) or composing textures
* Rope: a Sprite of linked texture strips
* Shape: a shape image
* Sprite: an image with animation
* Shader: an image drawn by a shader
* Text: an image displaying Canvas text
* Tilemap Layer: a special image displaying a layer in a tilemap
* Tile Sprite: an image with a tiling texture
* Video: an image showing a video
* Zone: a nonvisible rectangular area

Create a game object
--------------------

Usually, create and add game objects in the scene's `create()` method.

The `add` methods create and add at once:

```js
const sprite = this.add.sprite(0, 0, 'mummy');
```

The `make` methods do the same, when given `add: true`:

```js
const sprite = this.make.sprite({ x: 0, y: 0, key: 'mummy', add: true });
// OR
const sprite = this.make.sprite({ x: 0, y: 0, key: 'mummy' }, true);
```

Game objects can be instantiated and then added manually: 

```js
const sprite = this.add.existing(new Phaser.GameObjects.Sprite(this, 0, 0, 'mummy'));
```

Game objects can be created in a disabled state:

```js
const sprite = this.add.sprite(0, 0, 'mummy').setActive(false).setVisible(false);
```

Specifically, _added to a scene_ means a game object is added to the scene display list (if displayable) and update list (if updatable). Groups, Path Followers, and Sprites are updatable. 

You can create game objects without adding them to the scene. They aren't displayed at all.

```js
const sprite = this.make.sprite({ x: 0, y: 0, key: 'mummy', add: false });
// OR
const sprite = this.make.sprite({ x: 0, y: 0, key: 'mummy' }, false);
```

```js
const sprite = new Phaser.GameObjects.Sprite(this, 0, 0, 'mummy');
```

Remove a game object
--------------------

Temporarily remove a game object:

```js
sprite.setActive(false).setVisible(false);
```

Permanently remove a game object:

```js
sprite.destroy();
```

Destroyed game objects can't be reused and shouldn't be accessed. You can detect a destroyed game object by `gameObject.scene === undefined`.

All game objects are destroyed when the scene is stopped, so you don't need to do that yourself.

Textures
--------

Textured game objects hold a texture and texture frame:

```js
const sprite = this.add.sprite(0, 0, 'mummy', 1);

console.log(sprite.texture.key); // → 'mummy'
console.log(sprite.frame.name); // → 1
```

The `texture` argument (`'mummy'`) is the key (name) of the texture to load into the sprite when creating it. It has no other significance.

Textured game objects can't be created without a texture. They will receive the "default" texture (32 × 32 transparent):

```js
const sprite = this.add.sprite(0, 0);
console.log(sprite.texture.key); // → '__DEFAULT'
console.log(sprite.displayWidth, sprite.displayHeight); // → 32, 32
```

Use an invisible sprite instead, or a Zone.

Change texture frames:

```js
sprite.setFrame(2);

```

Change texture:

```js
const sprite = this.add.sprite(0, 0, 'mummy');

sprite.loadTexture('bat');
console.log(sprite.texture.key); // → 'bat'
```

For better performance, combine images into spritesheets or atlases and use `setFrame()` instead of `loadTexture()`.

Loading or playing an animation can also change a Sprite's texture:

```js
const sprite = this.add.sprite(0, 0, 'mummy');

sprite.play('snakeAttack');
console.log(sprite.texture.key); // → 'snake'
```

Position, origin, and size
--------------------------

`x` and `y` are the game object's local position (if within a Container) or local and world position (if not within a Container).

`originX` and `originY` place the game object onto its position: (0, 0) is the top-left and (1, 1) is the bottom-right. Most game objects have a default origin of (0.5, 0.5), the center. Flipping, rotation, and scaling happen from the origin.

For most game objects that have `displayWidth` and `displayHeight` properties, use those properties to get or set a game object's visual size. `displayWidth` is `width * scaleX` and `displayHeight` is `height * scaleY`.

`width` and `height` are a game object's intrinsic or unscaled size. For frame-based objects (Image, Sprite), these are the size of the current texture frame and you shouldn't set them. For others (Container, TileSprite), you can set an intrinsic size this way.

`displayOriginX` is `width * originX` and `displayOriginY` is `height * originY`. They are unrelated to `displayWidth` and `displayHeight`, since they refer to the intrinsic size.

For texture frames with a custom pivot set (usually in the texture atlas), the game object origin is updated automatically when changing frames.

`angle` (degrees, -180 to 180) and `rotation` (radians, -π to π) are the same attribute, in different units. 0 is rightward.

Use `flipX` and `flipY` instead of negative scale values.

Alpha
-----

`alpha === 0` is very similar to `visible === false`.

Tint
----

Tint is an additive color effect on a game object's texture, a bit like dye. Tints are stronger away from white (0xffffff), weaker toward white, and more opaque toward black (0). Pure white is no tint at all and pure black is a complete (opaque) black.

Tint fill is an opaque fill, like a paint bucket fill.

The four corners of a game object's texture can be tinted separately.

Depth
-----

Game objects are rendered by their position in the display list, start to end (or back to front). By default this is the order you added them to the scene in.

You can adjust this by moving game objects directly or by setting a depth sort order.

State
-----

Use `state` for simple values.

```js
mummy.state = 'sleeping';
bat.state = 'movingLeft';
treasure.state = 10;
```

Use the data store for a more structured approach, or lots of data:

```js
mummy.setData('health', 3);
mummy.getData('health'); // → 3
```

Use `name` to identify your game objects.

Events
------

Game objects emit events directly.

Each game object emits ADDED_TO_SCENE, REMOVED_FROM_SCENE, and DESTROY.

Interactive game objects also emit interaction events.

Videos also emit playback events.

Actions
-------

Creation patterns
-----------------

`make` methods are flexible work and well with structured data, like JSON.

Groups provide `create()` and `createMultiple()` methods.

There are simple ways to organize game object creation without extending classes:

```js
function create() {
  const mummy = createMummy.call(this, 0, 0);
}

function createMummy(x, y) {
  return this.add.mummy(x, y, 'mummy');
}
```

You can add creator and factory methods without extending classes:

```js
function create() {
  const mummy = this.add.mummy(0, 0);
}

Phaser.GameObjects.GameObjectFactory.register('mummy', function (x, y) {
  return this.sprite(x, y, 'mummy');
}
```

Extending game objects
----------------------

Most beginners shouldn't extend game object classes yet.

Choose a class to extend and call `super()` with all required arguments.

```js
class MummySprite extends Phaser.GameObjects.Sprite {
  constructor(scene, x, y, texture = 'mummy', frame = 0) {
    super(scene, x, y, texture, frame);
    // …
  }
}
```

Phaser game object classes don't **add** themselves to the scene, so `super()` will not do that. Add the game object in the scene:

```js
this.add.existing(new MummySprite(this, 0, 0));
```

or in the class:

```js
this.scene.add.existing(this);
```

If you override the class's `preUpdate()` method, call the superclass method as well:

```js
preUpdate(time, delta)
{
  super.preUpdate(time, delta);
  // …
}
```

Debugging
---------