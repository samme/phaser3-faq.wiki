- [Modular Game Worlds in Phaser 3 — Static Maps](https://medium.com/@michaelwesthadley/modular-game-worlds-in-phaser-3-tilemaps-1-958fc7e6bbd6)
- [Modular Game Worlds in Phaser 3 — Dynamic Platformer](https://itnext.io/modular-game-worlds-in-phaser-3-tilemaps-2-dynamic-platformer-3d68e73d494a)
- [Modular Game Worlds in Phaser 3 — Procedural Dungeon](https://itnext.io/modular-game-worlds-in-phaser-3-tilemaps-3-procedural-dungeon-3bc19b841cd)

Tileset images
--------------

Every tilemap layer needs at least one tileset image to render. You assign this with `addTilesetImage()`.

`load.image()` is fine for this, but you can also use `load.spritesheet()` (with the appropriate frame dimensions) if you want to use the the same tileset image as a multiframe texture for other game objects like sprites. (And if you want `createFromObjects()` to assign texture frames automatically, you must use `load.spritesheet()`.)

Object layers
-------------

### Check your object properties

```js
const map = this.add.tilemap(/*…*/);

const [firstObjectLayer] = map.objects;

console.info('Object properties in %s:', firstObjectLayer.name);
console.table(firstObjectLayer.objects);

console.info('Object custom properties in %s:', firstObjectLayer.name);
console.table(firstObjectLayer.objects.map(o => o.properties));
```

Collision shapes
----------------

- [tilemap/collision/matter detect collision with tile](https://labs.phaser.io/edit.html?src=src/tilemap/collision/matter%20detect%20collision%20with%20tile.js)