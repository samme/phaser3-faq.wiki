- [Modular Game Worlds in Phaser 3 — Static Maps](https://medium.com/@michaelwesthadley/modular-game-worlds-in-phaser-3-tilemaps-1-958fc7e6bbd6)
- [Modular Game Worlds in Phaser 3 — Dynamic Platformer](https://itnext.io/modular-game-worlds-in-phaser-3-tilemaps-2-dynamic-platformer-3d68e73d494a)
- [Modular Game Worlds in Phaser 3 — Procedural Dungeon](https://itnext.io/modular-game-worlds-in-phaser-3-tilemaps-3-procedural-dungeon-3bc19b841cd)

Summary
-------

- Tilemap file: a [Tiled JSON](https://doc.mapeditor.org/en/latest/reference/json-map-format/) or CSV file
- Tilemap:
  - Layer data: a 2-dimensional array (grid) of tiles, identified by index or name
    - Tile: a tile placed on a map layer
  - Tileset: a mapping of tile IDs onto a tileset image
  - Object layer: a nonrenderable layer with object data, created in Tiled
- Tilemap layer: a game object on the scene display list, rendering one map layer data

The basic procedure is:

1. Load a tileset image
2. Load a tileset file, if using one
3. Create a tilemap object
4. Assign a tileset image to the tilemap
5. Create a tilemap layer, specifying one or more tilesets for it

Tileset images
--------------

Every tilemap layer needs at least one tileset image to render. You assign this to the map with `addTilesetImage()`.

`load.image()` is fine for this, but you can also use `load.spritesheet()` (with the appropriate frame dimensions) if you want to use the tileset image as a multiframe texture for other game objects like sprites.

Tilemap from CSV
----------------

- [CSV map](https://labs.phaser.io/view.html?src=src/tilemap\csv%20map.js)

A CSV tilemap is a simple grid of tile IDs.

```csv
0,0,0,0
0,1,1,0
0,2,3,0
```

Load the map and tileset image.

```js
function preload() {
  this.load.tilemapCSV('map', 'assets/tilemaps/csv/catastrophi_level2.csv');
  this.load.image('tiles', 'assets/tilemaps/tiles/catastrophi_tiles_16.png');
}
```

Create the tilemap from the CSV map key. Since the CSV data is just tile IDs, you need to give the tile dimensions that match the tileset image.

```js
function create() {
  const map = this.make.tilemap({ key: 'map', tileWidth: 16, tileHeight: 16 });
  // …
}
```

Add the tileset image to the map and create a tilemap layer. A CSV map has only one layer data, at index `0`.

```js
function create() {
  // …
  const tileset = map.addTilesetImage('tiles');

  const layer = map.createLayer(0, tileset);
}
```

Tilemap from Tiled
------------------

- [Tiled JSON map](https://labs.phaser.io/view.html?src=src/tilemap\tiled%20json%20map.js)
- [Tiled multiple tilesets](https://labs.phaser.io/view.html?src=src/tilemap\tiled%20%20multi%20tileset.js)
- [Static Maps](https://medium.com/@michaelwesthadley/modular-game-worlds-in-phaser-3-tilemaps-1-958fc7e6bbd6): **Building a Map in Tiled**

In Tiled,

- Create a map. Choose **uncompressed** data format.
- [Export as JSON](https://doc.mapeditor.org/en/latest/manual/preferences/#export-options)
  - Embed tilesets
  - Detach templates
  - Resolve object types and properties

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