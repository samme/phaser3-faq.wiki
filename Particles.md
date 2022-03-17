![Flare particles burst](https://labs.phaser.io/screenshots/game%20objects/particle%20emitter/fireworks.png)

Particle managers
-----------------

    const particles = this.add.particles('textureKey');

A particle manager is the actual game object on the scene display list and update list.

Particle emitters
-----------------

    const emitter1 = particles.createEmitter();

### Flow emitters

Emitters in flow mode (the default mode) release particles periodically, based on `frequency` and `quantity`. `frequency` is a time interval (period, in ms) so the true frequency is 1000 / frequency. The particle flow per second is

    quantity * 1000 / frequency

Particles last for `lifespan` in ms and then disappear.

### Exploding emitters