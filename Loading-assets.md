- [Loader changes in Phaser v.3.60](https://github.com/photonstorm/phaser/blob/master/changelog/3.60/Loader.md)

Strategy
--------

- Load assets before using them
- [Load shared assets in a "boot" or "preload" scene](https://codepen.io/samme/pen/dyjQggG) and any non-shared assets in the scene they will be used in 
- Use a scene payload to load small assets before the scene `preload()` callback, if needed
- For special cases, run the scene loader manually and access the newly loaded assets in event callbacks
- You can remove assets if they are no longer needed to save some memory

Assets
------

There are many [types](https://newdocs.phaser.io/docs/3.60.0/Phaser.Loader.FileTypes), and you can read about all of them.

Assets need to be loaded before you can use them, but once loaded, they are available everywhere. It doesn't matter which loader or scene loaded them. Once loaded they are in the Texture Manager (`this.textures`) or the asset caches (`this.cache`).

Use unique keys (names) for assets.

Where to load assets
--------------------

In a single-scene game, you'll load assets in that scene, naturally.

In a multi-scene game, it's convenient to load shared assets in a "boot" or "preloader" scene and then start the other scenes afterwards. Any non-shared assets can be loaded in the scene that uses them, and removed if necessary when that scene shuts down.

The loader
----------

Each scene has a loader plugin, `this.load`, for loading assets.

Adding files to the loader
--------------------------

Each asset-loading method queues a resource by key and URL. You use the key to identify the asset later.

```js
this.load.image('treasure', 'treasure.png');
```

And each also has an [object config format](https://newdocs.phaser.io/docs/3.55.2/Phaser.Loader.FileTypes):

```js
this.load.image({ key: 'treasure', url: 'treasure.png' });
```

And each also has an array format:

```js
// Array of keys
this.load.image([ 'treasure', 'conch' ]);

// Array of config objects
this.load.spritesheet([
  { key: 'mermaid', url: 'mermaid.png', frameConfig: { frameWidth: 16, frameHeight: 16 } },
  { key: 'merman', url: 'merman', frameConfig: { frameWidth: 16, frameHeight: 16 } }
]);
```

As a shortcut, passing `key` only sets the `url` as well, using a default extension (by asset type):

```js
this.load.image('treasure');
// Queues { key: 'treasure', url: 'treasure.png' }
```

If you don't care for the key/URL distinction, you can pass:

```js
this.load.image({ key: 'treasure.png', extension: '' });
```

Then the asset key and URL are identical.

The loader will not add assets with duplicate keys (per asset type) at all:

```js
this.load.image('sky', 'sky1.png');
// 'sky1.png' will be queued and stored as texture 'sky', once loaded

// OOPS:
this.load.image('sky', 'sky2.png');
// 'sky2.png' will not be queued at all

```

Some `key` exceptions:

- For some asset types (`script()`, sometimes `pack()`), you won't use the key again to retrieve anything, so it's not very important which key you choose.
- For `plugin()`, `sceneFile()`, and `scenePlugin()`, `key` must be the global class name of the plugin or scene.

You can write your own asset manifest pretty easily:

```js
const files = {
  animation: [/* … */],
  audio: [/* … */],
  image: [/* … */],
  spritesheet: [/* … */],
};

this.load.animation(files.animation);
this.load.audio(files.audio);
this.load.image(files.images);
this.load.spritesheet(files.spritesheet};
```

A [File Pack](https://newdocs.phaser.io/docs/3.60.0/focus/Phaser.Loader.LoaderPlugin-pack) could do as well:

```js
this.load.pack('pack1', {
  section1: {
    files: [
      { type: 'image', key: 'conch', url: 'conch.png' },
      { type: 'spritesheet', key: 'mermaid', url: 'mermaid.png', frameConfig: {/* … */} }
    ]
  }
});
```

A File Pack needs at least one named section. If you're loading all the pack assets at once, it doesn't really matter what the names are.  The docs describe a method for downloading pack sections separately, but if you want to do this it seems more practical to download the entire pack with `load.json()` then select sections from the JSON data and pass those into `load.pack()`.

You can add assets to the load queue while the loader is running:

```js
this.load.json('level1');
this.load.on('filecomplete-json-level1', (key, type, data) => {
  this.load.image(data.images);
  this.load.spritesheet(data.spritesheets);
});
```

`load.multiatlas()`, `load.pack()`, and `load.spine()` work this way.

preload()
---------

Most of the time you will load assets in a scene `preload()` method.

When `preload()` returns, the loader starts automatically, then `create()` is called only after loading finishes. In the meantime the scene is in a `LOADING` state and still updates and renders any of its game objects, but doesn't call scene `update()`. You can show load progress this way.

Scene payload
-------------

A scene payload is alternative to `preload()` that lets you load assets right when the scene starts. It's often used when you need to load a few small assets to use **during** `preload()`, and you don't want the trouble of starting an extra scene (and its loader) before that. A scene loading a payload is not in a `LOADING` state and can't update or render anything, so it's best to keep payloads small.

The pack object structure is the same as the `files` portion of a [pack file](https://newdocs.phaser.io/docs/3.60.0/focus/Phaser.Loader.LoaderPlugin-pack) section.

```js
const sceneConfig = {
  pack: {
    files: [
      { type: 'json', key: 'settings', url: 'settings.json' },
      { type: 'image', key: 'bar', url: 'bar.png' }
    ]
  },
  init: function () {
    this.game.registry.merge(this.cache.json.get('settings'));
  },
  preload: function () {
    const loadingBar = this.add.image(0, 0, 'bar');
    // …
  }
};
```

Background loading
------------------

To load assets outside of `preload()`, you add files as usual, listen for completion events, and then start the loader yourself.

```js
this.load
  .image(['conch', 'treasure', 'trident'])
  .once('complete', () => {
    // All files complete
  })
  .start();
```

It's fine if two processes both "start" the loader. If it's already running, the start call is ignored.

```js
button1.once('pointerdown', () => {
  this.load
    .video('macaque')
    .once('filecomplete-video-macaque', () => {
      this.add.video(0, 0, 'macaque');
    })
    .start();
});

button2.once('pointerdown', () => {
  this.load
    .video('macaw')
    .once('filecomplete-video-macaw', () => {
      this.add.video(0, 0, 'macaw');
    })
    .start();
});
```

Other scenes should listen for "add" events from the game caches or Texture Manager:

```js
this.cache.audio.on('add', (cache, key) => {
  if (key === 'music') {
    this.sound.play('music');
  }
});

this.textures.on('addtexture', (key) => {
  if (key === 'map') {
    this.add.image(0, 0, 'map');
  }
});
```

Removing assets
---------------

You can remove assets to save memory. Remove any game objects or scene objects (e.g., Sounds) using these assets first! 

Remove textures from the Texture Manager:

```js
this.textures.remove('conch');
```

and other assets from their respective caches:

```js
this.cache.audio.remove('chime');
this.cache.json.remove('settings');
```

Removing assets to reuse their keys for different assets is usually a bad idea.

