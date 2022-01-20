You can mask cameras and game objects. There are two kinds of masks.

Bitmap mask
-----------

![A bunny masked by a ring](https://labs.phaser.io/screenshots/display/masks/bitmap%20mask%20alpha.png)

A bitmap mask is created from any textured game object (e.g., Image, Blitter, Particle Manager). The mask shows through pixels with alpha 1 on the source texture or (if inverted) through pixels with alpha 0. Alpha values between 1 and 0 show partly. The pixel color doesn't matter.

Geometry mask
-------------

![A sci-fi scene masked by a Pacman shape](https://labs.phaser.io/screenshots/display/masks/geometry%20mask/image%20mask%20arc.png)

A geometry mask is created from a Graphics game object. The mask shows through filled regions on the graphic or (if inverted) through unfilled regions. The fill color doesn't matter.

Creating masks
--------------

There a few ways to create masks but the clearest are

```js
const image = this.add.image(/*…*/);
const mask = image.createBitmapMask();
```

```js
const graphics = this.add.graphics(/*…*/);
const mask = graphics.createGeometryMask();
```

Typically you don't want to show the mask source directly. You can either hide it or keep it off the display list:

```js
const image = this.add.image(/*…*/).setVisible(false);
// OR
const image = this.make.image({/*…*/}, false);
```

But for debugging you may want to keep the mask source partly visible:

```js
const image = this.add.image(/*…*/).setAlpha(0.5);
```

With a geometry mask any filled shapes in the graphic will clip the mask targets. The fill color doesn't matter, so I usually use `0` (black). You can fill as many shapes as you need.

```js
graphics.fillStyle(0).fillCircle(0, 0, 100).fillCircle(25, 25, 50);
```

Then assign the masks to cameras or game objects:

```js
this.cameras.main.setMask(mask);
```

```js
layer.setMask(mask);
```

or remove them:

```js
layer.clearMask();
``` 

You can invert the mask:

```js
mask.invertAlpha = true;
```

You move, rotate, or scale the mask source, not the mask object itself. For bitmap masks, you can also change the source alpha.

Several game objects can share a mask, but a game object can have only one mask. The mask always acts in global space.

The mask source (game object) mustn't be in inside a Container.