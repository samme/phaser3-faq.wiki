![Flare particles burst](https://labs.phaser.io/screenshots/game%20objects/particle%20emitter/fireworks.png)

Particles are not so difficult, but there are a lot of details. Read the docs and examples closely.

Particle manager
----------------

    const manager = this.add.particles('textureKey');

A particle manager is the actual game object on the scene display list and update list. You can change its position, rotation, scale, alpha, visibility, and depth like other game objects, and you can add or remove emitters at any time.

Particle emitter
----------------

    const emitter1 = manager.createEmitter({/* config */});

You can reconfigure an emitter at any time with `fromJSON(/* config */)`, or set individual properties by method, e.g. `setPosition()`.

Emitters are on unless you use `{ on: false }`.

### Flow

Emitters in flow mode (the default mode) release particles periodically, based on `frequency` and `quantity`. Phaser's `frequency` is actually a time interval (period) so the true frequency is 1000 / `frequency`. The particle flow per second is

    1000 * quantity / frequency

The default frequency is `0`, which means every update, but since that can vary you may want to give an explicit value instead.

Particles last for `lifespan` and then disappear. The default lifespan is 1000 ms.

You can stop emitter flow with `stop()` and restart with `start()`.

### Explode

`explode()` switches out of flow mode and releases particles immediately. It uses the passed `quantity`, `x`, and `y` values or the same values from the emitter. but you can override these with the method arguments.

### Emit particles manually

`emitParticle()` works like `explode()` but it doesn't switch the emitter out of flow mode.

### Motion

Particles are "fired" from the emitter with a velocity determined by

- the `moveToX` and `moveToY` coordinates if set; or
- `speedX` and `speedY` if set; or
- `angle` and `speed`

With `moveTo` the particles move continuously toward the target coordinates and arrive at the end of their life.

### Emitter ops

![Four emitters with stepped angle](https://labs.phaser.io/screenshots/game%20objects/particle%20emitter/stepped%20angle.png)

Emitter ops (operations? operators? — we will never know) are meta. They can hold a single value or a rule for generating a value.

For "emit-only" ops you can give a single value, a random range, a stepped range, or a custom function.

For the other ops you can give a random range or a stepped range (for the emit phase); or a single value, an eased range, or a custom function (for the update phase); or an object with `onEmit` and `onUpdate` to work in both phases.

A stepped range advances at one step per particle emit, so the step cycle interval is

    1000 * quantity / frequency / steps

These will make more sense if you look at the examples.

### Death zones

They kill the particles when they enter or leave the zone (as you specify). Position the zone accordingly!

### Emit zones

![](https://labs.phaser.io/screenshots/game%20objects/particle%20emitter/random%20emit%20zone.png)

Random emit zones can use a Geom shape, path, or curve source, or anything with a `getRandomPoint()` method. For Geom shapes the zone is the shape's area.

Edge emit zones can use a Geom shape, path, or curve source, or anything with a `getPoints(quantity, stepRate)` method. For Geom shapes the points come from the shape edges. For [a custom source](http://phaser.io/examples/v3/view/game-objects/particle-emitter/digital-rain "Digital Rain") the "edges" can be anything; you're really generating a sequence of points.

### Bounds

When set the particles bounce off the interior edges, depending on the emitter `bounce`.

Gravity wells
-------------

Gravity wells can be added to the particle manager. 

    manager.addGravityWell(/* TODO */);

Particles
---------

You receive a particle in the `deathCallback`, `emitCallback`, `onEmit`, `onUpdate`, and gravity well `update()` callbacks.

`lifeT` is the particle's standardized life, from 0 (start) to 1 (end).