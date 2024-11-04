The [DataManager](https://docs.phaser.io/api-documentation/class/data-datamanager) component is in 

- The game [registry](https://docs.phaser.io/api-documentation/class/game#registry)
- Each scene's [data](https://docs.phaser.io/api-documentation/class/scene#data)
- A game object's [data](https://docs.phaser.io/api-documentation/class/gameobjects-gameobject#data), after `getData()` or `setData()` is called

You can also create one for your own purposes:

```js
const playerInventory = { data: null, events: new Phaser.Events.EventEmitter() };

playerInventory.data = new Phaser.Data.DataManager(playerInventory);

playerInventory.events.on('setdata', console.log);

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

- The game `registry` sends events through the game's `events`. The `parent` argument is the game.
- The scene `data` sends events through the scene's `events`. The `parent` argument is the scene.
- A game object's `data` sends events through the game object itself. The `parent` argument is the game object.

[SET_DATA](https://docs.phaser.io/api-documentation/event/data-events#set_data) means an entry was **created**.

[CHANGE_DATA](https://docs.phaser.io/api-documentation/event/data-events#change_data) means an existing entry was **written to**, not necessarily changed — but you can detect a change by comparing `value` and `previousValue` in the callback.
