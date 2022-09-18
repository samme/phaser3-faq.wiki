Tile Sprites are image game objects with a repeating texture.

The texture frame can be positioned and scaled independently of the game object using `tilePositionX`, `tilePositionY`, `tileScaleX`, `tileScaleY`, etc.

You can resize the sprite itself with `setSize()` and scale with `setScale()` or `setDisplaySize()`, etc. The usual rule applies:

    display size == size * scale

In WebGL mode it's best to use a texture with power-of-two dimensions to avoid antialiasing.

Each Tile Sprite creates its own texture, so don't use too many or make them very large.

