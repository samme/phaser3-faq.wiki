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

There are a lot of [config options](https://photonstorm.github.io/phaser3-docs/Phaser.Types.Core.html#.GameConfig), and you can read about all of them. For historical reasons, some config values can be set in two places: e.g., `width` and `height` are the same as `scale.width` and `scale.height`. For most cases, you should add scenes and any plugins directly to the game config (`scenes`, `plugins`), as that's the simplest method.

You rarely need to extend Phaser.Game, because you can do most everything through the configuration object or events.

Any special startup work should usually be done in the `preBoot` or `postBoot` callbacks.

`preBoot` runs only after [DOMContentLoaded](https://developer.mozilla.org/en-US/docs/Web/API/Window/DOMContentLoaded_event). `game.config` and `game.device` are available. **Some** `game.config` values could still be modified here and still take effect. Most game systems have not been set up yet. You can add scenes here. The game's `BOOT` event happens around the same time.

`postBoot` runs after all the game systems are ready and immediately before the first game loop step occurs. The game's `READY` event happens around the same time.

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

Events
------

Game or "core" events are emitted from the game's `events`.

`FOCUS` and `BLUR` represent the game window or frame gaining or losing focus by the user's mouse clicks or key presses.

`HIDDEN` and `VISIBLE` represent the game tab or window being hidden, switched away from, minimized, or restored, per the [Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API). Operating systems can differ here. `PAUSE` and `RESUME` usually occur also.
