Bitmap text is drawn from a bitmap texture frame and font data. It's fast and looks good, but you have a limited character set. If the source texture has white text characters then you can tint bitmap text game objects different colors in WebGL mode.

Sources
-------

There are a few ways to create the bitmap font:

### From an image and font data

Bitmap font generators make an image and XML data file. Use `load.bitmapFont()`:

```js
this.load.bitmapFont('desyrel', 'assets/fonts/bitmap/desyrel.png', 'assets/fonts/bitmap/desyrel.xml');
```

### From an atlas and font data

Load the image and XML data separately, then call `ParseFromAtlas()` to create the font.

- [bitmap text from atlas](https://labs.phaser.io/edit.html?src=src/game%20objects/bitmaptext/static/bitmaptext-atlas.js)

### Retro font

Load the image and then call `RetroFont.Parse()` with the font data.

Game objects
------------

Dynamic bitmap text has per-character display effects (via callbacks) and scrolling effects (via `scrollX` and `scrollY`). Static bitmap text doesn't.