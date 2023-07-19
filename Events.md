Phaser 3 uses a slightly modified [eventemitter3](https://github.com/primus/eventemitter3), as [Phaser.Events.EventEmitter](https://newdocs.phaser.io/docs/3.60.0/Phaser.Events.EventEmitter).

- Event names are strings
- The emitter chooses a default context (`this` value), but listeners can override this
- The emitter chooses the callback arguments
- `on()` is the same as `addListener()`
- `off()` is the same as `removeListener()`
- `off()` can match event name; event name and listener; or event name, listener, and context; but no other combination

Some Phaser classes (e.g., GameObject) extend Phaser.Events.EventEmitter directly, and some (e.g., Game, Scene) hold it on `events`.

You can emit and listen to your own events on these objects, but don't use any of Phaser's event names (e.g., "update"), and never remove listeners that aren't yours.

All of [Phaser's events](https://newdocs.phaser.io/docs/3.60.0/events) (names, default context, arguments) are defined in the API. It's a little safer to use Phaser's event name constants instead of plain strings.

Remember that event emitters just hook functions onto other functions. The emitter doesn't know or care what the listener belongs to. It's up to you to remove the listener when appropriate. 



