- [Modular Game Worlds in Phaser 3 — Static Maps](https://medium.com/@michaelwesthadley/modular-game-worlds-in-phaser-3-tilemaps-1-958fc7e6bbd6)
- [Modular Game Worlds in Phaser 3 — Dynamic Platformer](https://itnext.io/modular-game-worlds-in-phaser-3-tilemaps-2-dynamic-platformer-3d68e73d494a)
- [Modular Game Worlds in Phaser 3 — Procedural Dungeon](https://itnext.io/modular-game-worlds-in-phaser-3-tilemaps-3-procedural-dungeon-3bc19b841cd)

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