### How do I learn Phaser?

- [Learn Phaser](https://phaser.io/learn)
- [Notes of Phaser 3](https://rexrainbow.github.io/phaser3-rex-notes/docs/site/)
- [Ourcade](https://ourcade.co): [articles](https://blog.ourcade.co/posts/), [videos](https://www.youtube.com/channel/UCJyrgLkI9LcwzUhZXxrwpyA)
- [Unofficial Phaser Help Center: searches examples and API reference](https://helpcenter.phasereditor2d.com)
- [Examples][examples]
- [API Reference](https://photonstorm.github.io/phaser3-docs/index.html)

And see next questions.

### I'm new to web development

- [Getting started with Phaser 3](https://phaser.io/tutorials/getting-started-phaser3)

### I'm new to JavaScript

- [A re-introduction to JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript)
- [JavaScript guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)

### I know JavaScript but I've never made a game before / I've made a game before but I've never used Phaser

- [Making your first game](https://phaser.io/tutorials/making-your-first-phaser-3-game)

### Are then any large/real games made with Phaser?

Yes, see [featured games](http://phaser.io/games).

### Should I use Phaser 3 or Phaser 2/CE?

Probably Phaser 3, especially if you're new to both of them.

Phaser 3 doesn't have

- [Creature animations](https://github.com/photonstorm/phaser/issues/3640)
- Box2D physics
- P2 physics
- Impact physics

See

- [Dev Logs](https://phaser.io/phaser3/devlog) for progress reports
- [feature requests](https://github.com/photonstorm/phaser/issues?q=is%3Aissue+is%3Aopen+label%3A%22💖+Feature+Request%22)

### Will Phaser 2 code work in Phaser 3?

No.

### Should I convert this Phaser 2 project/tutorial to Phaser 3?

Probably not, especially if you're new to Phaser 3.

### Does Phaser 3 use [PixiJS](http://www.pixijs.com)?

No.

### What is Phaser v3.50?

Phaser v3.50 (**not** 3.5) is a major revision of Phaser 3, with a lot of new features and a few breaking changes. Most projects should work with few or no changes, but it depends on which parts of the library you're using. See changes in the [news release](http://phaser.io/news/2020/12/phaser-350-released "Phaser 3.50.0 Released") and [CHANGELOG-v3.50.md](https://github.com/photonstorm/phaser/blob/master/CHANGELOG-v3.50).

[Phaser Examples](http://phaser.io/examples) are all updated for v3.50 but you may find some older Phaser 3 tutorials are not.

### What is Phaser 4?

Phaser 4 is the next-generation version, in early development.

- [Welcome to Phaser 4](https://phaser.discourse.group/t/welcome-to-phaser-4/9535)

### When will Phaser 4 be done?

Early 2022. Follow the dev logs on [Patreon](https://www.patreon.com/photonstorm) or the phaser-4 channel on [Discord](https://phaser.io/community/discord).

### Can I use Phaser 4 in production?

No.

### Which Phaser am I using?

Look in the browser console after creating a game, or in `Phaser.VERSION`.

### Should I use _phaser.js_ or _phaser.min.js_?

Use _phaser.js_ until your game is done, then switch to _phaser.min.js_.

_phaser.min.js_ is the minified (packed) build.

### But I switched and now my game doesn't work! :(

That is nearly impossible. Make sure you haven't switched Phaser **versions** by accident (look in browser console). 

### Which web server should I use (on my own computer)?

There are [many](https://gist.github.com/willurd/5720255 "Big list of http static server one-liners") and you may have some already installed.

If you already have [Node](https://nodejs.org/en/)/npm, then [http-server](https://www.npmjs.com/package/http-server) is a good choice. Install once with

    npm i -g http-server

Then run in your project directory:

    http-server . -c-1 --open

`-c-1` means _don't cache_ and `--open` means open a browser.

### How should I organize my project?

There's no particular requirement, except one HTML file that loads the Phaser library and your own game script.

### How can I code in modules?

Use a bundler such as [parcel](https://parceljs.org), [rollup](https://rollupjs.org/guide/en/) or [webpack](https://webpack.js.org).

Phaser 3 is not [an ES module](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) so you can't `import` it directly in the browser.

### Can I use ES6 syntax?

Yes. If you're publishing a game for general use, you should probably transpile it.

### How do I use Phaser with TypeScript?

Since v3.17.0, Phaser's declaration file is included.

It's usually found automatically, but if it's not, you can add [node_modules/phaser/types/phaser.d.ts](https://github.com/photonstorm/phaser/blob/master/types/phaser.d.ts) to the `files` entry of your project's [tsconfig](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html) file.

- [phaser3-typescript-project-template](https://github.com/photonstorm/phaser3-typescript-project-template)

### Can Phaser do (something) / How can I do (something) with Phaser?

Study the [examples](http://labs.phaser.io).

### How do I use the API Reference?

Start at [new Phaser.Game()](https://photonstorm.github.io/phaser3-docs/Phaser.Game.html#Game) or the **Scene** menu or search [Phaser Chains](https://chains.phasereditor2d.com).

### How can I fix errors in the [API docs](https://photonstorm.github.io/phaser3-docs/index.html) or TypeScript definitions?

Make a pull request. Phaser uses the [JSDoc](http://usejsdoc.org) format and generates the TypeScript definitions from them for each release.

- [TypeScript definitions](https://github.com/photonstorm/phaser/blob/master/README.md#typescript-definitions)

### How do I use Phaser with [webpack](https://webpack.js.org)?

[phaser3-project-template](https://github.com/photonstorm/phaser3-project-template) is a simple configuration, and there are others.

### How do I make a custom build of Phaser?

See [phaser3-custom-build](https://github.com/photonstorm/phaser3-custom-build) or [phaser3-project-template-custom-build](https://github.com/photonstorm/phaser3-project-template-custom-build).

### I tried to run my Phaser game and all I see is a blank page/black canvas.

Open the browser console and look for errors.

### Why don't my assets load?

Look in your browser's address bar. If you see a `file:` URL, you need to run a local web server and open the game from there instead. The URL in the address bar should start with `http:` or `https:`, like `http://localhost` or `http://127.0.0.1`.

Open your browser's console and look for errors.

If you see _Not found_ errors, open the **full URL** and check it for mistakes.

If you see error messages similar to _Cross origin requests are only supported for HTTP_, you need to run a local web server and open the game from there instead.

If you see errors similar to _Origin [origin] is not allowed by Access-Control-Allow-Origin_, you can try making cross-origin requests.

### How do I load cross-origin assets?

Set `loader.crossOrigin` to `'anonymous'` in your game config, or use `this.load.setCORS('anonymous')`. But this doesn't guarantee the cross-origin request will succeed; the server hosting the asset also has to agree to share it.

If you're loading assets from the same origin (usually the same domain or server), don't set `crossOrigin`.

### Do I have to load the assets I need in every scene?

No. All of Phaser's caches are global. Assets need to be loaded (only once) before they can be used, in any scene.

### How do I make a loading progress indicator?

Bind to the loader's `start`, `progress`, and `loadcomplete` events during the preload callback, or earlier.

### I need per-file loading progress.

Bind to the `fileprogress` event.

- [file progress event](http://labs.phaser.io/edit.html?src=src\loader\loader%20events\file%20progress%20event.js)

### Can I queue files during loading?

Yes.

### How can I make a game object stay the same size when the camera zooms?

- Scale the object by the camera zoom; or
- [Create a second camera and split your game objects between it and the main camera](http://phaser.io/examples/v3/view/camera/ignore), using [ignore](https://photonstorm.github.io/phaser3-docs/Phaser.Cameras.Scene2D.Camera.html#ignore__anchor) (this is a bit of a pain); or
- Create a second scene atop the first.

### How do I pause/resume the game?

Call [pause](https://photonstorm.github.io/phaser3-docs/Phaser.Scenes.ScenePlugin.html#pause__anchor) or [resume](https://photonstorm.github.io/phaser3-docs/Phaser.Scenes.ScenePlugin.html#resume__anchor) on each scene.

### How do I stop the game from pausing when switching tabs/applications?

You can't.

This is not a true game pause but the browser suspending the page, which necessarily halts the update loop.

Use the game events [BLUR](https://photonstorm.github.io/phaser3-docs/Phaser.Core.Events.html#event:BLUR), [FOCUS](https://photonstorm.github.io/phaser3-docs/Phaser.Core.Events.html#event:FOCUS), [HIDDEN](https://photonstorm.github.io/phaser3-docs/Phaser.Core.Events.html#event:HIDDEN), and [VISIBLE](https://photonstorm.github.io/phaser3-docs/Phaser.Core.Events.html#event:VISIBLE) to respond to these changes.

[setTimeout](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/setTimeout) calls may run as often as once per second while in the background, depending on the browser. [Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers) can run more frequently. 

### How does AUTO choose the renderer?

It chooses WebGL if the device appears to support it and Canvas (2d) otherwise.

### How do I make a high-resolution canvas?

In v3.15, pass a `resolution` value larger than 1 in the game config.

Since v3.16, [`resolution` is unsupported](https://github.com/photonstorm/phaser/issues/4417).

### How do I scale/resize the game canvas?

Since v3.16, use the [Scale Manager](https://photonstorm.github.io/phaser3-docs/Phaser.Scale.ScaleManager.html).

- [Scale Manager examples](https://labs.phaser.io/index.html?dir=scalemanager/).

### Why do my sprites look blurry?

Set `antialias: false` or `pixelArt: true` in your game config. You don't need to set both.

- [Round pixels changes](https://github.com/photonstorm/phaser/blob/master/CHANGELOG.md#round-pixels-changes)

### Why is my text blurry?

Avoid scaling a Text object or the game canvas larger than 100%. Avoid positioning a Text object on fractional pixels or origin.

### How do scenes work?

A [scene](https://photonstorm.github.io/phaser3-docs/Phaser.Scene.html) is like a self-contained "world" within the game. Every game has at least one scene. If you've used `preload()`, `create()`, or `update()`, then you've already used a scene.

In multi-scene games, a scene can be a "screen", a menu, a level, or a window.

- **What is a Scene?** etc. in [Scenes guide part 1 in Phaser 3 Dev Log #119](https://phaser.io/phaser3/devlog/119)
- **Scene Updating and Rendering** etc. in [Scenes guide part 2 in Phaser 3 Dev Log #121](https://phaser.io/phaser3/devlog/121)
- [Let's talk about scenes](https://github.com/jdotrjs/phaser-guides/blob/master/Basics/Part3.md)
- [Scenes summary](https://gist.github.com/samme/01a33324a427f626254c1a4da7f9b6a3)
- [Scenes examples](http://phaser.io/examples/v3/category/scenes) (mostly technical demos)
- Play through [Cavern Quest](https://samme.itch.io/cavern-quest) and watch the scenes panel.

### How do I use `this` in a scene?

- Within a scene's method hooks (init, preload, create, update), `this` is [the scene itself](https://photonstorm.github.io/phaser3-docs/Phaser.Scene.html).
- If you define your own scene methods, call them as `this.method(…)` to keep the scene context.
- If you pass a callback that uses `this`, **you must also pass a callback context** or use an [arrow function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions). Pass `this` if you want to keep the scene context. An arrow function will also keep the same context.
- If you pass a callback that doesn't use `this`, you don't need to pass a callback context.

### Can I use just one scene?

For simple games, yes. Most of the examples are written this way.

### When should I use different scenes?

It depends, but if you want to pause it, start/restart it, or move it, it could be a scene.

### How do I switch scenes?

`this.scene.start('key')` stops the current scene and starts another (named by 'key'). Using only [start](https://photonstorm.github.io/phaser3-docs/Phaser.Scenes.ScenePlugin.html#start), you can move through scenes one at a time.

[launch](https://photonstorm.github.io/phaser3-docs/Phaser.Scenes.ScenePlugin.html#launch), [run](https://photonstorm.github.io/phaser3-docs/Phaser.Scenes.ScenePlugin.html#run), and [switch](https://photonstorm.github.io/phaser3-docs/Phaser.Scenes.ScenePlugin.html#switch) are variations on start. They affect the calling scene differently.

- [Scenes summary](https://gist.github.com/samme/01a33324a427f626254c1a4da7f9b6a3)

### How do I restart a scene?

`this.scene.restart()` or `this.scene.launch('key')`

### What happens when I stop/restart a scene?

When you stop a scene, the scene's display and update lists are emptied and the game objects they contained are destroyed (unlinked). The scene systems (clock, input, physics, tweens) shut down and clear their own data and event handlers. The scene's own event handlers are **not** cleared. The scene becomes inactive and invisible, but it's still there, and it can be started again.

When you restart a scene, it's stopped and then started again, calling `init()`, `preload()`, and `create()`.

### Why do I get errors when I restart a scene?

Look at the error message and trace. You may be able to figure out which object or event handler is involved.

- Before restarting, remove any scene event handlers (`this.events`) that reference game objects.
- Before restarting, reset your own state variables, if you have any.
- Avoid `setInterval()` and `setTimeout()`.

### What's the difference between a scene's `add` and `make` methods?

The [add methods](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.GameObjectFactory.html) use ordered arguments and register the new object with scene.

The [make methods](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.GameObjectCreator.html) use configuration objects and register the new object with the scene **only if specified, or by default, depending on the method**. You might always pass an `add`/`addToScene` value to avoid confusion.

### How do I add a child sprite?

Phaser 3's display list is flat (mostly), so there are no child sprites. It does have a special game object, [Container](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.Container.html), that applies transformations to its children (including other containers).

Blitters and particle managers act like simple containers for their children (bobs and particle emitters).

### Can I nest containers?

Yes.

### Can I mask a container?

Yes, only if that container is not in another container.

### Can I mask a game object in a container?

Yes, only if the mask source is not in the container.

### Can I set a container's origin?

No, but you can position children around (0, 0).

### How do I extend a game object?

You can use the traditional ES5 form, the Phaser.Class helper, or ES6 classes.

The most common mistake is to add the instance to the scene incorrectly or not at all. From the scene, you can call

    // `this` is the scene
    this.add.existing( new ExtendedObject(this, x, y, texture, frame) );

or from the class

    // `this` is the new game object
    this.scene.add.existing(this);

For a physics-enabled game object, use the physics plugin's `existing` method also:

    this.physics.add.existing( new ExtendedObject(this, x, y, texture frame) );

Every game object constructor's first argument is `scene`. _Cannot read property 'queueDepthSort' of undefined_ often comes from omitting this argument.

When in doubt, imitate the [factory method](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.GameObjectFactory.html) of the parent class. Make sure you're passing every required argument to the parent constructor.

You can also write your own [factory method](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.GameObjectFactory.html) and call it, or register your game object with the plugin manager.

- [custom game object, with registerGameObject()](http://labs.phaser.io/edit.html?src=src\plugins\custom%20game%20object.js)
- [extending Arcade Sprite](http://labs.phaser.io/view.html?src=src/physics/arcade/extending%20arcade%20sprite.js)
- [custom Sprite class, ES6](http://labs.phaser.io/view.html?src=src/game%20objects/sprites/custom%20sprite%20class%20ES6.js)

### How do I run a game object's `update` method automatically?

- Bind the method to the scene's `update` event (you must also unbind it!); or
- Add the game object to a group and set the group's `runChildUpdate`; or
- [Use a plugin](https://github.com/samme/phaser-plugin-update)

If the game object has a `preUpdate` method (such as a Sprite, but not an Image), you can [override the `preUpdate` method instead](http://labs.phaser.io/edit.html?src=src/game%20objects\sprites\custom%20sprite%20class%20ES6.js). Make sure you call the parent class's method as well.

- [#3378](https://github.com/photonstorm/phaser/issues/3378)

### How do I make a button?

Make an [interactive game object](http://labs.phaser.io/index.html?dir=input/game%20object/) and go from there. See [Buttons in Phaser 3](https://snowbillr.github.io/blog/2018-07-03-buttons-in-phaser-3/).

### Do I have to remove tweens when they complete?

No.

### Do I have to remove timer events when they complete?

No.

### Which physics system should I use?

[Arcade Physics](https://photonstorm.github.io/phaser3-docs/Phaser.Physics.Arcade.ArcadePhysics.html) is a simple, high-performance model. It uses only circular or rectangular shapes.

Impact Physics is similar. You'll probably use it only if you're already familiar with it (from ImpactJS).

[Matter](https://photonstorm.github.io/phaser3-docs/Phaser.Physics.Matter.MatterPhysics.html) is a full-body physics engine.

### Do Arcade Physics bodies rotate?

Geometrically, no.

### Can I give a sprite more than one Arcade Physics body?

No.

### How do I find out which sprite is colliding?

Use the arguments in the [collision callback](https://photonstorm.github.io/phaser3-docs/global.html#ArcadePhysicsCallback).

### What's the difference between an Arcade Physics body's _blocked_ and _touching_?

_blocked_ is a collision/overlap with the world bounds, a tile, or a static body. 

_touching_ is a collision/overlap between two bodies (dynamic or static), but not _embedded_.

_embedded_ is a collision/overlap between two bodies where, on at least axis, both bodies aren't moving.

- [blocked, touching, and embedded](http://phaser.io/examples/v3/view/physics/arcade/blocked-touching-and-embedded)

### Why do my tilemap tiles show small gaps/lines/seams?

It's a visual artifact of normal WebGL rendering. Use a tool to [extrude the tileset image](https://github.com/sporadic-labs/tile-extruder).

### Why do I get the warning _The AudioContext was not allowed to start. It must be resumed (or created) after a user gesture on the page_?

This is normal when using Phaser with Web Audio in Chrome. By itself it doesn't signify a problem. Phaser will automatically resume the audio context when the user clicks/taps. Sound may be muted before that, though.

If your game doesn't use sound, disable it and you won't see the warning:

```js
new Phaser.Game({ audio: { noAudio: true } });
```

### How do I fix/debug my game?

- Open the console. Read errors and warnings.
- Expand error stack traces. Find the last point your own code was involved.
- Break on exceptions. Examine values in the debugger.
- If the problem isn't in the paused function, step backwards through the call stack and find it.
- Don't use the minified script (`phaser.min.js`) during development; the traces are hard to read. Use `phaser.js` instead.

Use Phaser's debugging tools:

- Arcade Physics debug
- Matter Physics debug
- [renderDebug()](https://photonstorm.github.io/phaser3-docs/Phaser.Tilemaps.Tilemap.html#renderDebug) for tilemap layers
- [enableDebug()](https://photonstorm.github.io/phaser3-docs/Phaser.Input.InputPlugin.html#enableDebug) for input hit areas

Use a plugin:

- [Debug Body Colors Plugin](https://github.com/samme/phaser-plugin-debug-body-colors) for Arcade Physics
- [Debug Draw Plugin](https://github.com/samme/phaser-plugin-debug-draw)
- [Scene Watcher Plugin](https://github.com/samme/phaser-plugin-scene-watcher)

Check your code against [Phaser's API documentation](https://photonstorm.github.io/phaser3-docs/).

Use [your browser's debugging tools](https://developers.google.com/web/tools/chrome-devtools/javascript/). You don't have to use Chrome; most of these are similar across the main browsers.

A few tools can be especially helpful for games:

- Conditional breakpoints (especially [Safari](https://webkit.org/blog/5435/breakpoint-options/)).
- [Canvas inspector (Safari)](https://webkit.org/blog/8452/canvas-debugging/)
- [Spector](https://spector.babylonjs.com) (Chrome, Firefox, WebGL only)
- [Web Audio Editor (Firefox)](https://developer.mozilla.org/en-US/docs/Tools/Web_Audio_Editor)

### Cannot read property '_property_' of undefined / undefined is not an object / undefined is not a function

You tried to read a property from an [undefined value](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined), which is impossible (`undefined` has no properties).

You need to find the expression that evaluated to undefined. Firefox and Safari give more helpful error messages in this respect.

If `this` is involved, you've likely made a scope error: either accessing an undefined scope (this === undefined) or a scope different from the object you're expecting (so missing the named property).

### How do I ask for help?

Help people help you. :)

Clearly describe your original problem, e.g., **what you expect to happen and what happens instead**. Remember only you know how your game is supposed to work and what it's supposed to look like.

Provide a runnable example or the minimal code to produce the problem.

If there is an error message, include the error message and trace.

_I want to X but it doesn't work_, by itself, is not a good way to ask for help.

### Why doesn't my question get answered?

Possibly:

- It's not clear what you're asking
- You haven't given enough information
- The code is too long/complex to assess
- People who know the answer haven't seen your question yet

### Why is my game slow?

Use your browser's Performance/Profile/Timeline tool to identify bottlenecks. Usually, you'll use the **Bottom-Up** view or sort by **Self Time**.

Generally, it depends, but try:

- Combine images into atlases/spritesheets
- Render same-texture and same-blend-mode objects consecutively (by keeping them adjacent on the display list)
- Reduce the use of nested Containers, complex Graphics, or Text
- Reduce texture dimensions
- Reduce game canvas dimensions

If the game slows consistently over a few seconds, you may have made a programming mistake, e.g.,

- drawing repeatedly to a Graphic without clearing it
- adding duplicate event handlers

### Where can I publish my game (for free)?

On [itch.io](https://itch.io/docs/creators/faq) ([cli](https://itch.io/docs/butler/)) or [GitHub Pages](https://pages.github.com) or [Surge](https://surge.sh/pricing).

[Node-based apps](https://devcenter.heroku.com/articles/deploying-nodejs) can be deployed on [Heroku](https://www.heroku.com/pricing).

[examples]: http://labs.phaser.io