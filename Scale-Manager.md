![A debug view of the scale manager's values](https://repository-images.githubusercontent.com/314664684/cf308080-d4ba-11eb-8edd-6786eb2fc0d2)

It's on the game's `scale` or `this.scale` in a scene.

Configure in the [scale property of the game config](https://newdocs.phaser.io/docs/3.55.2/Phaser.Types.Core.ScaleConfig). Some values (e.g., `width`, `height`) can also be put directly in the [game config](https://newdocs.phaser.io/docs/3.55.2/focus/Phaser.Types.Core.GameConfig).

Easy mode
---------

Use scale mode [FIT](https://newdocs.phaser.io/docs/3.55.2/focus/Phaser.Scale.ScaleModes.FIT) and skip the rest.

Debugging Scale Manager issues is a bit of a hassle, and requires some CSS/HTML knowledge.

Parent
------

The parent is where you want to insert the game canvas. The default parent is the [document body](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/body), representing the browser window. This is the simplest setup, and generally all you need is

```css
body { margin: 0; height: 100%; overflow: hidden }
```

You can give an [HTML Element](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) or its [id](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/id) as a `parent` config value. (There's no warning if you give a bad `id`, so you may want to look once in the DOM Inspector to verify that the canvas was inserted where it should.) 

When `expandParent` is on (the default), Phaser will try to fix a zero-height parent and ancestors by giving them `height: 100%`.

Scaling/resizing
----------------

The Scale Manager does whole-canvas scaling or resizing, depending on the scale mode.

Scaling means canvas pixels are mapped onto CSS pixels, e.g.,

```html
<!-- 100×100 canvas is scaled up to fit 200×200 parent -->
<canvas width=100 height=100 style="width: 200px; height: 200px"></canvas>
```

The scaling modes are `FIT`, `ENVELOP`, `HEIGHT_CONTROLS_WIDTH`, and `WIDTH_CONTROLS_HEIGHT`.

`zoom` is a scale multiplier that can be used alone (i.e., with scale mode `NONE`) or with the other modes.

All scaling involves some pixel distortion, and scaling up will lose detail.

Resizing means canvas pixels are added or removed, e.g.,

```html
<!-- Canvas is resized to fit 200×200 parent -->
<canvas width=200 height=200></canvas>
```

If you set `antialiased: false` or `pixelArt: true` in the game config, Phaser will add [image-rendering: pixelated](https://developer.mozilla.org/en-US/docs/Web/CSS/image-rendering) or similar to the game canvas styles, but some browsers will always antialias a scaled WebGL canvas.

### NONE

No scaling or resizing, but it's still running and emits events.

### FIT

Scale to fit, meaning the largest size where both canvas dimensions don't exceed the parent. If the aspect ratios don't match, there will be gaps ("bars") one one axis.

### ENVELOP, HEIGHT_CONTROLS_WIDTH, WIDTH_CONTROLS_HEIGHT

Scale to fill, meaning the smallest size where both canvas dimensions meet the parent. If the aspect ratios don't match, the canvas will be clipped on one axis. You should ensure that only nonessential game content gets hidden.

### RESIZE

The canvas is resized to match the parent exactly.