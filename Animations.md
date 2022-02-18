![A spritesheet containing a knight animation ](http://labs.phaser.io/assets/animations/knight.png)

In Phaser, an animation is a timed texture–frame sequence played on a Sprite game object. (Other "animations" are done with tweens or timer events.)

Animations have to be created first, then played. They can be stored globally or locally (on one game object), but they work the same way.

Animations can use any texture or texture frame in the game's texture manager. Every animation frame references exactly one texture frame. There is no implicit reference to a texture or a sprite.

Creating animations
-------------------

Animations need to be created (defined) before they can be used. You can store them in the global Animations Manager or on a sprite.

You will usually need to remember the texture frame names. If you forgot, use

```js
function create () {
  // 'TEXTURE' is the texture key you loaded it with
  console.log(this.textures.get('TEXTURE').getFrameNames());
}
```

`this.textures.generateFrameNumbers()` is used for spritesheet-style (numeric) texture frame names and `this.textures.generateFrameNames()` is used for atlas-style frame names. Log the output of these methods. They produce only valid frame names, so they will reject incorrect texture keys or incorrect frame name patterns.

You don't have to use the generator methods. You can write the animation configs by hand. 

Trouble
-------

**Test your animations first** before you add game logic.

```js
this.add.sprite(32, 32).play('idle');
this.add.sprite(32, 64).play('walk');
// etc.
```