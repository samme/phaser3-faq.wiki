Game Objects are semipermanent objects you add to a game scene. Most are "sprites" of some sort.

Strategy
--------

- Create and add game objects in the scene's `create()` method, usually
- Toggle a game object's `active` and `visible` properties to enable or disable it
- Destroy a game object to permanently remove it

Game Objects
------------

* Bitmap Text: an image displaying text from a bitmap font
* Blitter: displays bobs (simple sprites). Good for custom particle effects or tile rendering
* Container: a display container for other objects
* DOM Element: a proxy holding an HTML element
* Extern: passed to an external renderer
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
* Shape: a visual shape, with fills and strokes
* Sprite: an image with animation
* Shader: an image drawn by a shader
* Text: an image displaying Canvas text
* Tilemap Layer: a special image displaying a layer in a tilemap
* Tile Sprite: a Sprite with a tiling texture
* Video: an image showing a video
* Zone: a nonvisible rectangular area

Create a game object
--------------------

Usually, create and add game objects in the scene's `create()` method.

```js
const sprite = this.add.sprite(0, 0, 'mummy');
```

```js
const sprite = this.make.sprite({ x: 0, y: 0, key: 'mummy', add: true });
// OR
const sprite = this.make.sprite({ x: 0, y: 0, key: 'mummy' }, true);
```

```js
const sprite = this.add.existing(new Phaser.GameObjects.Sprite(this, 0, 0, 'mummy'));
```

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