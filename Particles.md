![Flare particles burst](https://labs.phaser.io/screenshots/game%20objects/particle%20emitter/fireworks.png)

Particle managers
-----------------

    const manager = this.add.particles('textureKey');

A particle manager is the actual game object on the scene display list and update list. You can change its position, rotation, scale, alpha, visibility, and depth like other game objects, and you can add or remove emitters at any time.

Particle emitters
-----------------

    const emitter1 = manager.createEmitter({/* config */});

You can reconfigure an emitter at any time with `fromJSON(/* config */)`, or set individual properties by method, e.g. `setPosition()`.

Emitters are on by default; if you want explosions only then create it with `{ on: false }`.

### Flow

Emitters in flow mode (the default mode) release particles periodically, based on `frequency` and `quantity`. Phaser's `frequency` is actually a time interval (period) so the true frequency is 1000 / `frequency`. The particle flow per second is

    quantity * 1000 / frequency

The default frequency is `0`, which means every update, but since that can vary you may want to give an explicit value instead.

Particles last for `lifespan` in ms and then disappear.

You can stop emitter flow with `stop()` and restart with `start()`.

### Explode