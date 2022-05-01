You need to create a game, of course.

```js
new Phaser.Game({
  scene: {
    create: function () {
      this.add.text(0, 0, 'Hello world');
    }
  }
});
```

Configuration
-------------

There are a lot of [config options](https://photonstorm.github.io/phaser3-docs/Phaser.Types.Core.html#.GameConfig), and you can read about all of them. For historical reasons, some config values can be set in two places: e.g., `width` and `height` are the same as `scale.width` and `scale.height`.

For most cases, you should add scenes and any plugins directly to the game config, as that's the simplest method.

Any special startup work should usually be done in the `preBoot` or `postBoot` callbacks.

`preBoot` runs only after [DOMContentLoaded](https://developer.mozilla.org/en-US/docs/Web/API/Window/DOMContentLoaded_event). `game.config` and `game.device` are available. **Some** `game.config` values can still be modified here. Most game systems have not been set up yet. You can add scenes to the game here. The game's `BOOT` event happens around the same time.

`postBoot` runs after all the game systems are ready and immediately before the first game loop step occurs. The game's `READY` event happens around the same time. The game loop starts immediately after `postBoot`.

```js
new Phaser.Game({
  // …
  callbacks: {
    preBoot: function (game) {
      console.log(game.config);
    },
    postBoot: function (game) {
      console.log(game.canvas);
    }
  }
});
```

### Rendering

Phaser.AUTO (the default) is [WebGL](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API) if available or [Canvas](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) otherwise.

The default settings are `antialias: true`, `antialiasGL: true`, and `roundPixels: false`.

`pixelArt: true` **includes** `antialias: false`, `antialiasGL: false`, and `roundPixels: true`.

Events
------

Game or "core" events are emitted from the game's `events`.

`FOCUS` and `BLUR` represent the game window or frame gaining or losing focus by the user's mouse clicks or key presses.

`HIDDEN` and `VISIBLE` represent the game tab or window being hidden, switched away from, minimized, or restored, per the [Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API). Operating systems can differ here. `PAUSE` and `RESUME` events usually occur at the same time.
