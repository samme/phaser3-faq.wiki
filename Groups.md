Groups are logical containers for game objects. They're not displayable (that would be a [Container](https://github.com/samme/phaser3-faq/wiki/Containers)).

Groups are used for

- Keeping a list of game objects (technically a set)
- Batch creating game objects
- Pooling (recycling) game objects
- Calling a game object's `update()` method automatically

Creating groups
---------------

    const group = this.add.group();

If you give a config argument it's interpreted as both [GroupConfig](https://newdocs.phaser.io/docs/3.55.2/focus/Phaser.Types.GameObjects.Group.GroupConfig) and [GroupCreateConfig](https://newdocs.phaser.io/docs/3.55.2/focus/Phaser.Types.GameObjects.Group.GroupCreateConfig), meaning it will create some members if `key` (texture) is included (see [Batch creation](#batch-creation)). `active` is ambiguous.

Groups as sets
--------------

This has some advantages over managing your own array of game objects:

- Duplicates are never added
- You can add and remove without any splicing
- Destroyed game objects are removed automatically

Game objects can belong to more than one group.

Group size
----------

The group size is `group.getLength()` or `group.children.size`.

Iterate a group
---------------

`getChildren()` and `children.entries` are identical.

```js
for (const member of group.getChildren()) {}

group.getChildren().forEach((member) => {});

// With `iterate()` you must not add or remove group members during the loop
group.children.iterate((member) => {});

// With `each()` you may add or remove group members during the loop
group.children.each((member) => {});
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

An inactive group doesn't update its children.

## Groups in colliders

You can pass a group directly to a physics collider.

```js
this.physics.add.overlap(group);
```

## Batch creation

If you use `classType` it must have the constructor arguments `(scene, x, y, texture, frame)`, like Image or Sprite.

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
// You must pass at least `key` (texture) to `createMultiple()`. `defaultKey` isn't used.
group.createMultiple({
  key: 'block',
  quantity: 12,
  createCallback: (member) => {
    /*…*/
  },
});
```

Beware that before Phaser v3.60 `createMultiple()` applies default values (`setAlpha`, `setXY`, etc.) **after** member constructors and `createCallback` are called.

## Groups as pools

![Space invaders as a group pool](https://labs.phaser.io/screenshots/game%20objects/group/sprite%20pool.png)

In pooling you create game objects once and then recycle them as needed. **Inactive** game objects (also called **dead** or **unused**) are retrieved and reactivated when needed. **Active** game objects (also called **alive** or **used**) are deactivated when no longer needed. You will usually toggle a game object's visibility at the same time. In Arcade Physics groups, you should toggle `body.enable` as well.

You can use `getFirstAlive(false)` and `getFirstDead(false)` to **select** (not create) existing pool members that are active or inactive, respectively.

For creation/reactivation you usually use `get()`, which is a shortcut for `getFirstDead(true)`.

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
