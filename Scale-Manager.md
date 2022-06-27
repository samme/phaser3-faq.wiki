![Mobile game example](https://labs.phaser.io/screenshots/scalemanager/mobile%20game%20example.png)

The Scale Manager is a global system found on the game's `scale` property and on each scene's `scale` property (`this.scale`). Its `width` and `height` (`this.scale.width` and `this.scale.height`, in a scene) are the current game dimensions.

Configure it in the [scale property of the game config](https://newdocs.phaser.io/docs/3.55.2/Phaser.Types.Core.ScaleConfig). Some config values (e.g., `width`, `height`, `parent`) can also be put directly in the [game config](https://newdocs.phaser.io/docs/3.55.2/focus/Phaser.Types.Core.GameConfig).

Easy mode
---------

Use scale mode [FIT](https://newdocs.phaser.io/docs/3.55.2/focus/Phaser.Scale.ScaleModes.FIT) or [NONE](https://newdocs.phaser.io/docs/3.55.2/focus/Phaser.Scale.ScaleModes.NONE) and the default parent.

Debugging Scale Manager issues is a bit of a hassle, and requires some CSS/HTML knowledge.

Parent
------

The parent is where you want to insert the game canvas. The default parent is the [document body](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/body), representing the browser window. This is the simplest setup, and generally all you need is

```css
body { margin: 0; }
```

If you've turned off `expandParent`, you would use

```css
html { height: 100%; }
body { margin: 0; height: 100%; }
```

Sometimes

```css
html { overflow: hidden; }
```

is also needed.

You can give an [HTML Element](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) or its [id](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/id) as a `parent` config value. Generally, the parent needs an effective height that isn't `auto` for scaling/resizing to work correctly.

When `expandParent` is on (the default), Phaser will try to fix a zero-height parent and ancestors by giving them `height: 100%`.

Scaling/resizing
----------------

The Scale Manager does whole-canvas scaling or resizing, depending on the scale mode.

**Scaling** means canvas pixels are mapped onto CSS pixels, e.g.,

```html
<!-- 100×100 canvas is scaled up to fit 200×200 parent -->
<canvas width=100 height=100 style="width: 200px; height: 200px"></canvas>
```

The game dimensions (`width`, `height`, `gameSize`) stay the same; only the display size (`displaySize`) changes.

The scaling modes are `FIT`, `ENVELOP`, `HEIGHT_CONTROLS_WIDTH`, and `WIDTH_CONTROLS_HEIGHT`.

`zoom` is a scale multiplier that can be used with any mode, including `NONE`.

All scaling involves some pixel distortion, and scaling up will lose detail.

**Resizing** means canvas pixels are added or removed, e.g.,

```html
<!-- Canvas is resized to fit 200×200 parent -->
<canvas width=200 height=200></canvas>
```

If you set `antialiased: false` or `pixelArt: true` in the game config, Phaser will add [image-rendering: pixelated](https://developer.mozilla.org/en-US/docs/Web/CSS/image-rendering) or similar to the game canvas styles, but some browsers will always antialias a scaled WebGL canvas.

### NONE

No scaling or resizing, but the Scale Manager is still running and emits events.

You can use `resize()` in this mode. You can even call `resize()` within a `RESIZE` event callback, **if** you compare the `prevWidth` and `prevHeight` arguments to the current game dimensions (otherwise you'll get stuck in a loop).

### FIT

Scale the canvas to fit the parent on both axes. If the aspect ratios don't match, there will be gaps ("bars") one one axis.

You can use `setGameSize()` in this mode, but that's unusual.

### HEIGHT_CONTROLS_WIDTH, WIDTH_CONTROLS_HEIGHT

Scale the canvas to fit the parent on the controlling axis. If the aspect ratios don't match, there will be either gaps or overflow on the non-controlling axis.

You can use `setGameSize()` in these modes, but that's unusual.

### ENVELOP

Scale the canvas to fill the parent on both axes. If the aspect ratios don't match, the canvas will be clipped on one axis. You should ensure that only nonessential game content gets hidden.

You can use `setGameSize()` in this mode, but that's unusual.

### RESIZE

The canvas is resized to match the parent exactly, without scaling. Scene cameras with a default viewport are also resized automatically.

**Don't** use `resize()` or `setGameSize()` in this mode, that's not what it's for. You should be using scale mode `NONE` and `resize()` for your own custom scaling.

Responsive games
----------------

Orientation
-----------

Full screen
-----------

Problems
--------

![A debug view of the Scale Manager's values](https://repository-images.githubusercontent.com/314664684/cf308080-d4ba-11eb-8edd-6786eb2fc0d2)

- [phaser-plugin-debug-game-scale](https://github.com/samme/phaser-plugin-debug-game-scale)

