![Flare particles burst](https://labs.phaser.io/screenshots/game%20objects/particle%20emitter/fireworks.png)

Particles are not so difficult, but there are a lot of details. Read the docs and examples closely.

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

`explode()` switches out of flow mode and releases particles immediately. `emitParticle()` does the same without switching out of flow mode. Both use emitter's current `quantity`, `x`, and `y` but you can override these with the method arguments. Other properties you can simply update between emits:

```
emitter
  .setAngle(0)
  .emitParticle(1);
```

### Motion

Particles are "fired" from the emitter with a velocity determined by

- `angle` and `speed` if set; or
- the `moveToX` and `moveToY` coordinates if set; or
- `speedX` and `speedY`

With `moveTo` the particles move continuously toward the target coordinates and arrive at the end of their lifespan.

### Emitter ops

![Four emitters with stepped angle](https://labs.phaser.io/screenshots/game%20objects/particle%20emitter/stepped%20angle.png)

Emitter ops (operations? operators? — we will never know) are meta. They can hold a single value or a rule for generating a value.

For "emit-only" ops you can give a single value, a random range, a stepped range, or a custom function.

For the other ops you can give a random range or a stepped range (for the emit phase); or a single value, an eased range, or a custom function (for the update phase); or an object with `onEmit` and `onUpdate` to work in both phases.

These will make more sense if you look at the examples.

Gravity wells
-------------

Gravity wells can be added to the particle manager. 

    manager.addGravityWell(/* TODO */);

Particles
---------

You receive a particle in the `onDeath`, `onEmit`, `onUpdate`, and gravity well update callbacks.

`lifeT` is the particle's standardized life, from 0 (start) to 1 (end).