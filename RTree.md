Phaser 3 includes [RTree](https://newdocs.phaser.io/docs/3.55.2/Phaser.Structs.RTree), a spatial index class based on [RBush](https://github.com/mourner/rbush). Phaser uses it for Arcade Physics bodies, but you can also use it yourself.

Nodes are indexed by `{ left, right, top, bottom }`. Most of the Geom classes have these properties, but game objects don't.

You can change this by overriding a tree's `toBBox()` ("to bounding box") method:

```js
// This tree is for 2d vectors.
const vTree = new Phaser.Structs.RTree();

vTree.toBBox = ({ x, y }) => ({ minX: x, maxX: x, minY: y, maxY: y });
vTree.load(vectors);
```

Tree searches are always by `{ minX, maxX, minY, maxY }`, no matter what you've given for `toBBox()`. But if you're doing the same conversion as for indexing then you can just call that method again:

```js
const results = vTree.search(vTree.toBBox({ x: 1, y: 1 }));
```