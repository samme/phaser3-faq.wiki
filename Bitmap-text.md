Bitmap text is drawn from a bitmap texture frame and font data. It's fast and looks good, but you have a limited character set.

Bitmap fonts
------------

### From an image and font data

Bitmap font generators make an image and XML data file. Use `load.bitmapFont()`:

```js
this.load.bitmapFont('key', 'font.png', 'font.xml');
```

### From an atlas and font data

Load the image and XML data separately, then call `ParseFromAtlas()` to create the font.

- [bitmap text from atlas](https://labs.phaser.io/edit.html?src=src/game%20objects/bitmaptext/static/bitmaptext-atlas.js)

### From a "retro font" image

Load the image and then call `RetroFont.Parse()` with the [font data](https://newdocs.phaser.io/docs/3.60.0/Phaser.Types.GameObjects.BitmapText.RetroFontConfig).

- [retro text 1](https://labs.phaser.io/view.html?src=src\game%20objects\bitmaptext\retro%20font\retro%20text%201.js)

Bitmap text
-----------

These are game objects that display text using the font. There are two classes, [BitmapText](https://newdocs.phaser.io/docs/3.60.0/Phaser.GameObjects.BitmapText) and [DynamicBitmapText](https://newdocs.phaser.io/docs/3.60.0/Phaser.GameObjects.DynamicBitmapText). They are both "dynamic" in the sense that you can change the text contents at any time. The difference is that DynamicBitmapText has [callbacks](https://newdocs.phaser.io/docs/3.60.0/Phaser.Types.GameObjects.BitmapText.DisplayCallbackConfig) for per-character rendering effects and [scrolling](https://labs.phaser.io/view.html?src=src\game%20objects\bitmaptext\dynamic\vertical%20scroller.js).
