Strategy
--------

- Load assets before using them
- Load shared assets in a "boot" scene and nonshared assets in the scene they will be used in 
- Use a scene payload to load small assets before `preload()`, if needed
- For special cases, run the scene loader manually and use event callbacks

Assets
------

There are many [types](https://photonstorm.github.io/phaser3-docs/Phaser.Loader.FileTypes.html), and you can read about all of them.

Assets need to be loaded (in the game caches or Texture Manager) before you can use them, but once loaded, they are available everywhere.

Use unique keys (names) for assets.

The loader
----------

Each scene has a loader plugin, `this.load`, for loading assets.

preload()
---------

`preload()` is a special scene method that lets you queue files for loading. When `preload()` returns, if the scene loader has any files queued (added), it will start loading automatically and the scene `create()` method will be called only after loading is finished.

Adding files to the loader
--------------------------

All the "load" methods queue a file by key (name) and URL.

```js
this.load.image('treasure', 'treasure.png');
// OR
this.load.image({ key: 'treasure', url: 'treasure.png' });
```

If you don't care for the key/URL distinction, pass the URL as `key` and omit `url`:

```js
this.load.image('treasure.png');
// OR
this.load.image({ key: 'treasure.png'});
```

Then keys and URLs are identical.

Each method can take an array, so there is no need to loop:

```js
this.load.image([
  'conch.png',
  'treasure.png',
  'trident.png'
]);
```

```js
this.load.spritesheet({
  { key: 'mermaid', url: 'mermaid.png', frameConfig: { frameWidth: 16, frameHeight: 16 } },
  { key: 'merman', url: 'merman', frameConfig: { frameWidth: 16, frameHeight: 16 } }
});
```

Thus you could write your own manifest pretty easily:

```js
const files = {
  animation: {/* … */},
  audio: {/* … */},
  image: {/* … */},
  spritesheet: {/* … */},
};

this.load.animation(files.animation);
this.load.audio(files.audio);
// …
```

But by then you're nearly writing a [File Pack](https://photonstorm.github.io/phaser3-docs/Phaser.Loader.FileTypes.PackFile.html):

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

The pack section name (`section1`) looks redundant here, but it is required.



