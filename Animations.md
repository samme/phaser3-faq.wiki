![A spritesheet containing a knight animation ](http://labs.phaser.io/assets/animations/knight.png)

In Phaser, an animation is a timed texture–frame sequence played on a Sprite game object.

Animations have to be created first, then played. They can be stored globally or locally (on one game object), but they work the same way.

Animations can use any texture frame, even from different textures. Each animation frame references one unique texture frame. There is no implicit reference to a texture or a Sprite.

Creating animations
-------------------

Animations need to be created (defined) before they can be used. You can store them in the global Animations Manager or on a Sprite.

You will usually need to remember the texture frame names. If you forgot, use

```js
function create () {
  // Use the texture key you loaded it with
  console.log(this.textures.get(textureKey).getFrameNames());
}
```

The helper methods `this.textures.generateFrameNumbers()` and `this.textures.generateFrameNames()` both **select** texture frame names according to a pattern and then **generate** an array of [AnimationFrame](https://newdocs.phaser.io/docs/3.55.2/Phaser.Types.Animations.AnimationFrame) objects that can be passed as the `frames` property. `generateFrameNumbers()` selects spritesheet-style frame names (indexes) and `generateFrameNames()` selects atlas-style frame names. They produce only valid frame names. Log the output of these methods if you run into trouble.

You don't have to use the generator methods. You can write the animation configs by hand. 

Trouble
-------

If you get errors loading or parsing spritesheets/atlases, stop and fix those first before creating animations.

**Test your animations** before you add game logic.

```js
this.add.sprite(32, 32).play('idle');
this.add.sprite(32, 64).play('walk');
this.add.sprite(32, 96).play('run');
// etc.
```