You need to create a game, of course.

```js
new Phaser.Game({
  scene: {
    create: function () {
      this.add.text(0, 0, 'Hello');
    }
  }
});
```

There are a lot of [config options](https://photonstorm.github.io/phaser3-docs/Phaser.Types.Core.html#.GameConfig), and you can read about all of them.

For historical reasons, some config values can be set in two places: e.g., `width` and `height` are the same as `scale.width` and `scale.height`.

You can verify your config values:

```js
new Phaser.Game({
  // …
  callbacks: {
    preBoot: function (game) {
      console.log(game.config);
    }
  }
});
```

You rarely need to extend Phaser.Game, because you can do most everything through the configuration object or events.

