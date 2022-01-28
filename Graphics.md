![A 3d scene in graphics](https://labs.phaser.io/screenshots/game%20objects/graphics/obj%20world.png)

A graphics game object is a dimensionless drawing surface.

It works as a stack of drawing commands, much like parts of the [Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API). You set fill and stroke styles and then draw simple shapes. The fill and stroke styles affect all shapes drawn **after**. To change the graphics object's contents you clear and redraw. (If you forget to clear, the graphics object will fill up and the game will slow down!)

You can set both current and default fill and stroke styles. The difference is that default styles are kept when the graphics object is cleared, but current styles are not.

A graphics game object also has common display properties (alpha, position, rotation, scale) that work much the same as in other game objects. Rotating and scaling happen from the graphics's (x, y), since it has no origin. It has no size or boundary either.



