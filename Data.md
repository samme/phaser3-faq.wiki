As in [DataManager](https://newdocs.phaser.io/docs/3.55.2/Phaser.Data.DataManager).

Game
----

The game `registry` is a global data store. It's available on each scene as `this.registry`. Events come from the game's `events` (`this.game.events` in a scene).

Scene
-----

Each scene has a data store (`this.data`), which is also a [scene plugin](https://newdocs.phaser.io/docs/3.55.1/Phaser.Data.DataManagerPlugin "DataManagerPlugin"). Events come from the scene's `events` (`this.events`).

Game objects
------------

A game object creates a data store (`this.data`) the first time you call `getData()` or `setData()`. Events come from the game object.

DIY
---

You can also create a dedicated store for your own purposes:

```js
const playerInventory = { data: null, events: new Phaser.Events.EventEmitter() };

playerInventory.data = new Phaser.Data.DataManager(playerInventory);
playerInventory.data.set('gold', 1);
```

Examples
--------

### To JSON and back

```js
const json = JSON.stringify(data.list);
// …
data.reset().merge(JSON.parse(json));
```

Events
------

SET_DATA means an entry was **created**.

CHANGE_DATA means an existing entry was **written to**, not necessarily changed — but you can detect a change by comparing `value` and `previousValue` in the callback.

For some applications SET_DATA isn't particularly important. You can initialize all the values at the start and then use CHANGE_DATA events only.
