Bitmap text is drawn from a bitmap texture frame and font data. It's fast and looks good, but you have a limited character set.

Bitmap fonts
------------

There are a few ways to load or create the bitmap font in Phaser:

### From an image and font data

Bitmap font generators make an image and XML data file. Use `load.bitmapFont()`:

```js
this.load.bitmapFont('key', 'font.png', 'font.xml');
```

### From an atlas and font data

Load the image and XML data separately, then call `ParseFromAtlas()` to create the font.

- [bitmap text from atlas](https://labs.phaser.io/edit.html?src=src/game%20objects/bitmaptext/static/bitmaptext-atlas.js)

### From a "retro font" image

Load the image and then call `RetroFont.Parse()` with the font data.

- [retro text 1](https://labs.phaser.io/view.html?src=src\game%20objects\bitmaptext\retro%20font\retro%20text%201.js)

Bitmap text
-----------

Bitmap Text is the standard game object class.

Dynamic Bitmap Text has per-character display effects (via callbacks) and scrolling effects (via `scrollX` and `scrollY`).