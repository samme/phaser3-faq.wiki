Groups are logical containers for game objects. They're not displayable (that would be a Container).

Groups are used for

- Keeping a list of game objects (technically a set)
- Batch creating game objects
- Pooling (recycling) game objects
- Calling a game object's `update()` method automatically

Groups as lists
---------------

You can add or remove game objects without having to do any splicing (as with an array).

```js
gems.add(gem);
collectibles.add(gem);
// …
collectibles.remove(gem);
inventory.add(gem);
```

If you destroy a game object it's removed from any groups automatically.

```js
gem.destroy();
```

Group size
----------

The group size is `group.getLength()` or `group.children.size`.

Iterate a group
---------------

`getChildren()` and `children.entries` are identical.

```js
for (const member of group.getChildren()) {
  /*…*/
}

group.getChildren().forEach((member) => {
  /*…*/
});

// With `iterate()` you must not add or remove group members during the loop
group.children.iterate((member) => {
  /*…*/
});

// With `each()` you may add or remove group members during the loop
group.children.each((member) => {
  /*…*/
});
```

Update group members
--------------------

Use `runChildUpdate` to call group members' `update()` methods automatically. It will happen via the scene `PRE_UPDATE` event, before scene `update()`. Only active members are updated.

Updatable game objects should be in only one updating group, so they don't get updated twice per step.

```js
const sprite = this.add.sprite(/*…*/);
sprite.update = function (time, delta) {
  /*…*/
};

const group = this.add.group({ runChildUpdate: true });
group.add(sprite);
```

You can toggle updates on or off:

```js
group.runChildUpdate = false;
```

## Groups in colliders

You pass a group directly to a collider.

```js
this.add.overlap(group);
```

## Batch creation

The `classType` must have constructor arguments `(x, y, texture, frame)`, like Image or Sprite.

```js
const group = this.add.group({
  classType: FancySprite,
  defaultKey: 'block',
  defaultFrame: 1,
});

group.create(0, 0);
group.create(0, 16);
group.create(0, 32);
```

```js
// You must pass at least `key` (texture)
group.createMultiple({
  key: 'block',
  quantity: 12,
  createCallback: (member) => {
    /*…*/
  },
});
```

Beware that `createMultiple()` applies default values (`setAlpha`, `setXY`, etc.) **after** member constructors and `createCallback` are called.

## Groups as pools

![Space invaders as a group pool](https://labs.phaser.io/screenshots/game%20objects/group/sprite%20pool.png)

In pooling you create game objects once and then recycle them as needed.

Inactive game objects (also called **dead** or **unused**) are retrieved and reactivated when needed.

Active game objects (also called **alive** or **used**) are deactivated when no longer needed.

You will usually switch sprite visibility at the same time.

```js
console.log(
  '%s | size: %d | max: %d | active: %d | inactive: %d | used: %d | free: %d | full: %s',
  group.name,
  group.getLength(),
  group.maxSize,
  group.countActive(true),
  group.countActive(false),
  group.getTotalUsed(),
  group.getTotalFree(),
  group.isFull()
);
```

## Physics groups

- [Arcade Sprite Pool](https://phaser.discourse.group/t/arcade-sprite-pool/1209)
