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

No, but many of the concepts, interfaces, and methods are similar.

### Does Phaser 3 use [PixiJS](http://www.pixijs.com)?

No.

### How should I organize my project?

### Can I use ES6?

Yes.

If you're publishing a game for general use, you'll need a transpiler.

### How do I scale the game canvas?

### Why do my sprites look blurry?

### How do I use Phaser with TypeScript?

### How do scenes work?

A scene is responsible for updating and displaying its own game objects. It also runs it own set of plugins.

By default, Phaser adds all the scenes you specify and starts the first one.

It can also run and display several scenes at once.

### Can I use just one scene?

For simple games, yes. Most of the examples are written this way.

### How do I switch scenes?

If you use `scene.start('key')`, you'll move through scenes one at a time, stopping the current one and starting the next.

The `launch`/`run`/`switch` methods can also start or resume a different scene.

### What happens when I stop/restart a scene?

### Why don't my assets load?

### How do I make a loading progress animation?

### I need per-byte loading progress

### How do I extend a game object?

### How do I run a game object's `update` method automatically?

- Bind to the scene's `update` event; or
- Add the game object to a group and set the group's `runChildUpdate`; or
- Use a plugin
- [#3378](https://github.com/photonstorm/phaser/issues/3378)

### Which physics system should I use?

### Do Arcade Physics bodies rotate?

Geometrically, no.

### Why do my tilemap tiles show small gaps/lines?

### What's a scene plugin?

### What's a global plugin?