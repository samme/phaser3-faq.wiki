Cameras and game objects can be masked.

A bitmap mask is created from any textured game object (e.g., Image). 

A geometry mask is created from a Graphics game object.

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

With a geometry mask any filled shapes in the graphic will clip the mask targets. The fill color doesn't matter, so I usually use `0` (black). You can fill as many shapes as you need.

```js
graphics.fillStyle(0).fillCircle(0, 0, 100);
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

Several game objects can share a mask, but a game object can have only one mask. 

The mask always acts in global space, in one place, the mask source.