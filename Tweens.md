- Examples
- Tween changes in v3.60

Basics
------

Tweens are a timed change in one or more numeric properties of one or more target objects. The targets are often game objects, but they can be anything.

```js
this.tweens.add({
  targets: sound,
  duration: 2000,
  volume: 0,
});
```

```js
this.tweens.add({
  targets: [ sprite1, sprite2 ],
  duration: 1000,
  x: -1,
  y: 1,
  alpha: 0
});
```

Tweens are discarded immediately once they complete. If you want to restart or seek a tween after it completes, create it with `{ persist: true }` or set its [persist](https://newdocs.phaser.io/docs/3.60.0/focus/Phaser.Tweens.Tween-persist) to `true` before it completes.

Properties
----------

You can put the target properties directly in the config:

```js
this.tweens.add({
  x: 1,
  y: 2
  // …
});
```

or in `props`:

```js
this.tweens.add({
  props: { x: 1, y: 2 }
  // …
});
```

You can tween the properties independently:

```js
this.tweens.add({
  x: { value: 1, duration: 1000, delay: 1000 },
  y: { value: 2, duration: 2000 }
  // …
});
```

Timing
------

Callbacks and events
--------------------

Counters
--------

Chains
------
