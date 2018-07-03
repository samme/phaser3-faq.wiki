How to learn:

- [Phaser README](https://github.com/photonstorm/phaser/blob/master/README.md)
- [Getting started with Phaser 3](https://phaser.io/tutorials/getting-started-phaser3)
- [Making your first game](https://phaser.io/tutorials/making-your-first-phaser-3-game)
- [Examples](http://labs.phaser.io)
- [API docs](https://photonstorm.github.io/phaser3-docs/index.html)
- [Source code](https://github.com/photonstorm/phaser/tree/master/src)

### I'm new to JavaScript

### I know JavaScript but I've never made a game before

### Should I use Phaser 3 or Phaser 2/CE?

Probably Phaser 3, especially if you're new to both of them.

Phaser 3 doesn't have

- A Scale Manager
- Video support
- Creature animations
- Spine animations

Phaser 3 probably won't have

- Box2d physics
- P2 physics

### Will Phaser 2 code work in Phaser 3?

Broadly, no. But many of the concepts, interfaces, and methods are similar.

### Does Phaser 3 use [PixiJS](http://www.pixijs.com)?

No.

### How do I scale the game canvas?

### Why do my sprites look blurry?

### Can I use ES6?

Yes.

### How do I use Phaser with TypeScript?

### How do scenes work?

### How do I make a loading progress animation?

### I need per-byte loading progress

### How do I extend a Game Object?

### How do I run a Game Object's `update` method automatically?

- Bind to the scene's `update` event; or
- Add it to a group and set `runChildUpdate`; or
- Use a plugin
- [#3378](https://github.com/photonstorm/phaser/issues/3378)

### Which physics system should I use?

### Do Arcade Physics bodies rotate?

Geometrically, no.

### Why do my tilemap tiles show small gaps/lines?