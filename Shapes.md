![Several isoboxes make a bird](https://labs.phaser.io/screenshots/game%20objects/shapes/iso%20birdie.png)

The Shape game objects are Arc, Curve, Ellipse, Grid, Isobox, Line, Polygon, Rectangle, Star, and Triangle. (These are different to the Geom shape classes, which aren't game objects at all.)

Shapes have natural dimensions (`width` and `height`) and can be scaled like sprites, where

    (width, height) * (scaleX, scaleY) == (displayWidth, displayHeight)

Some shapes have methods (`setSize()`, `setTo()`) for resizing the underlying geometry. For those that don't you may be able to hack it:

```js
// Modify 
shape.data

shape.updateDisplayOrigin();
shape.updateData();
``` 

Most shapes have a fill style and stroke style that can be changed at any time. There are no default styles, so if you don't set any you won't see anything.

```js
// OOPS no fillStyle
this.add.circle(0, 0, 10);
```

Shapes have a default origin of (0.5, 0.5). For shapes determined by several points it can be hard to figure out where the center is, though.