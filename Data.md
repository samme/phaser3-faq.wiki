As in [DataManager](https://newdocs.phaser.io/docs/3.55.2/Phaser.Data.DataManager), a data store.

- The game `registry` with events from `events` (`this.registry` and `this.game.events` in a scene)
- Each scene's `data` with events from `data`
- Each game object's `data` with events from the game object

You can also create one for your own purposes:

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
