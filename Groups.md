Groups are logical containers for game objects — lists, really. They're not displayable (that would be a Container).

Groups are used for

- Keeping a list of game objects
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

Group size is `group.getLength()` or `group.children.size`.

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

`update()` is called via the scene `PRE_UPDATE` event, before scene `update()`.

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

```js
group.add(spriteInGroup);
// …
this.add.overlap(sprite, group);
// …
// No problem:
spriteInGroup.destroy();
```

## Batch creation

The `classType` must have type signature `(x, y, texture, frame)`, like Image or Sprite.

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

Here you recycle game objects instead of creating and destroying them.

Inactive/free/dead game objects are retrieved and reactivated when needed.

Active/used/alive game objects are deactivated when no longer needed.
