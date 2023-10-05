- Examples
- Tween changes in v3.60

Basics
------

Tweens are a timed change in one or more numeric properties of one or more targets. The targets are often game objects, but they can be anything.

```js
this.tweens.add({
  targets: target,
  // …
});
```

```js
this.tweens.add({
  targets: [ target1, target2 ],
  // …
});
```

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
