On the web
----------

No setup required. Fork or remix:

- [Phaser Sandbox](https://phaser.io/sandbox)
- [Phaser 3 game template (Glitch)](https://glitch.com/edit/#!/phaser-3-game-template)
- [First Phaser 3 game (Codepen)](https://codepen.io/samme/pen/XYJaQE)
- [Phaser 3 game template (Codepen)](https://codepen.io/samme/pen/YeEWom)
- [Phaser 3 with Parcel (CodeSandbox)](https://codesandbox.io/s/phaser-3-with-parcel-11zdm)

You can upload your own assets on Glitch and CodeSandbox.

On your computer
----------------

You will need [a web server](https://github.com/samme/phaser3-faq/wiki/Web-servers), unless your [bundler](#bundlers) has one.

You don't have to use a bundler. The simplest setup is one HTML page, a Phaser script (`phaser.js`), and your game script. You can download the [First Phaser 3 game (zip)](https://codepen.io/cpe/pen/export/XYJaQE) to start from.

```html
<!DOCTYPE html>
<html lang="en">
<meta charset="utf-8">
<title>Phaser 3 game</title>
<style>html, body { height: 100%; margin: 0; }</style>

<body>
  <script src='https://cdn.jsdelivr.net/npm/phaser@3.87.0/dist/phaser.js'></script>
  <script>
    new Phaser.Game({
      scene: {
        create: function () {
          this.add.text(0, 0, 'Hello world');
        }
      }
    });
  </script>
</body>

</html>
```

### Choosing a Phaser script

Generally, use the latest Phaser 3 release for a new project.  If you've forked another project or are following a tutorial, use that Phaser version, and consider updating later. The biggest changes are in Phaser [v3.50](https://github.com/phaserjs/phaser/blob/master/changelog/3.50/CHANGELOG-v3.50.md) and [v3.60](https://github.com/phaserjs/phaser/blob/master/changelog/3.60/CHANGELOG-v3.60.md).

You can use any **one** of the alternative builds:

- `phaser.js`
- `phaser-arcade-physics.js` — without Matter Physics
- `phaser-core.js` — without Arcade/Matter Physics, Tilemaps, and some Loader file types
- `phaser-facebook-instant-games.js` — with [Facebook Instant Games](https://phaser.io/tutorials/getting-started-facebook-instant-games)
- `phaser-ie9.js` — with IE9 support

Use the unminified script (e.g. `phaser.js`) during development and switch to the minified one (e.g. `phaser.min.js`) before publishing your game. (I know some tutorials don't do this.) This will make it easier to read errors and step through the code during development.

### CDN

I use [Phaser 3 on jsDelivr](https://www.jsdelivr.com/package/npm/phaser), e.g., 

```html
<script src="https://cdn.jsdelivr.net/npm/phaser@3.87.0/dist/phaser.js" crossorigin></script>
```

You can choose any script in the [dist](https://www.jsdelivr.com/package/npm/phaser?path=dist) directory, and you can switch Phaser versions in the dropdown menu. Phaser 3 [plugins](https://www.jsdelivr.com/package/npm/phaser?path=plugins) and [types](https://www.jsdelivr.com/package/npm/phaser?path=types) are also in there.

### Source code

You don't need to download all of Phaser 3's source code (usually a zip file) unless you want to build it yourself.

If you do have the source code, you can use the script file at `dist/phaser.js` inside.

### Autocomplete, Intellisense, suggestions

If you've installed Phaser with npm then VS Code should find Phaser's type declarations automatically.

If you haven't installed Phaser with npm, you can try copying Phaser's [type declarations](https://www.jsdelivr.com/package/npm/phaser?path=types) directly into your project. Make sure the versions match.

### Modules

The default Phaser 3 build (`phaser.js`) is a CommonJS module, not an [ES module](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules), so you can't use it as a module directly in the browser:

```html
<!-- NO -->
<script type="module" src="phaser.js"></script>
``` 

```js
// NO, unless with a bundler
import Phaser from './phaser.js';
```

You can write your own code in ES modules; just use the `Phaser` global like usual.

```html
<script src='phaser.js'></script>
<script type='module' src='main.js'></script>
```

```js
/* global Phaser */

import { gameConfig } from './gameConfig.js';

new Phaser.Game(gameConfig);
```

Since Phaser v3.60, there's an experimental ES module build:

```js
import * as Phaser from './phaser.esm.js';

new Phaser.Game(/*…*/);
```

### NPM

    npm install phaser

You may want to stay within a minor version, e.g.,

    npm install phaser@~3.87

For beta testing:

    npm install phaser@beta

Beta releases are uncommon. You can check

    npm show phaser dist-tags

You can install from the development branch:

    npm install photonstorm/phaser#COMMIT

Then either build Phaser yourself or alias it to `src/phaser.js` for your bundler.

### Custom builds

They're done with Webpack and Phaser's source files. See details in [phaserjs/custom-build](https://github.com/phaserjs/custom-build). Also possible with [rollup](https://github.com/samme/phaser-rollup/tree/custom/phaser-v3.55.2).

You'll probably have to customize the entry point imports for each Phaser version. See [src/phaser.js](https://github.com/phaserjs/phaser/blob/master/src/phaser.js) for an example.

### Terser (minifier)

Remove all comments.

    terser({ format: { comments: false } })

or

    terser({ output: { comments: false } })

- [Terser: format options](https://terser.org/docs/options/#format-options)

### esbuild

Remove all [comments](https://esbuild.github.io/api/#legal-comments).

    esbuild.build({ legalComments: 'none' })

### Bundlers

[Webpack](https://webpack.js.org) is notoriously complicated, but better than it used to be. [Parcel](https://parceljs.org) and [Rollup](https://rollupjs.org) are easier. [ESBuild](https://esbuild.github.io) and [Vite](https://vitejs.dev) are newer and faster.

Parcel, Vite, and Webpack also bundle static assets, so you have to import them in your Phaser code. The imported value is the URL of the bundled asset, which you'll use in Phaser's load methods. You may be able to find a bundler plugin or build script that copies static assets without bundling them, if you prefer that. You **must** copy static assets when using multi-texture atlases or Spine atlases, because bundlers can't transform URLs inside those. If you're using npm and Mac/Unix, something like this can work:

```json
{
  "scripts": {
    "prebuild": "npm run copy-assets",
    "prestart": "npm run copy-assets",
    "copy-assets": "cp -Rv src/assets dist/assets"
  }
}
```

Vite and Webpack convert very small static assets to [data URLs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URLs), and these can't be loaded in Phaser. Turn off this feature.

Parcel and Vite output URLs from the base `/`. This is fine if you're publishing to the root of a domain, but if you're publishing to a subdirectory (such as on [itch.io](https://itch.io/games)), the links will break. Set the base URL to `./` instead.

Some bundler web servers act like a "single-page app" by serving the main page (usually `index.html`) instead of [404 Not Found](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404) for any URL with no matching resource. This is extremely confusing for game development because you'll get errors processing bad assets instead of proper network errors.

- [Official project templates](https://docs.phaser.io/phaser/getting-started/project-templates)
- [Community project templates on GitHub](https://github.com/search?q=phaser+template&type=repositories)
- [create-phaser-game](https://www.npmjs.com/package/@phaserjs/create-game) — a CLI tool that presents an interactive selection of official project templates and demo games

#### Parcel

- [parcel-plugin-static-files-copy](https://github.com/elwin013/parcel-plugin-static-files-copy) — for parcel v1
- [Targets: publicUrl](https://parceljs.org/features/targets/#publicurl) — set to `./` if publishing to a subdirectory

#### Vite

- [Static Asset Handling](https://vitejs.dev/guide/assets.html)
  - [The `public` directory](https://vitejs.dev/guide/assets.html#the-public-directory) — assets here are served and copied directly into the bundle, without importing
- [Build Options: build.assetsInlineLimit](https://vitejs.dev/config/build-options.html#build-assetsinlinelimit) — set to `0`
- [Shared Options: base](https://vitejs.dev/config/shared-options.html#base) — set to `./` if publishing to a subdirectory

#### Webpack

- [phaserjs/template-webpack](https://github.com/phaserjs/template-webpack)
- [copy-webpack-plugin](https://webpack.js.org/plugins/copy-webpack-plugin/)
- [Asset Modules](https://webpack.js.org/guides/asset-modules/) — use [resource assets](https://webpack.js.org/guides/asset-modules/#resource-assets) instead of [inline assets](https://webpack.js.org/guides/asset-modules/#inlining-assets) or [general assets](https://webpack.js.org/guides/asset-modules/#general-asset-type) (v5); or use [file-loader](https://v4.webpack.js.org/loaders/file-loader/) instead of [url-loader](https://v4.webpack.js.org/loaders/url-loader/) (v4).

#### Create React App

- [Using the Public Folder](https://create-react-app.dev/docs/using-the-public-folder/)

### Typescript

Phaser's type declarations are included if you install with npm. You can also download them from GitHub or [jsDelivr](https://www.jsdelivr.com/package/npm/phaser?path=types), in the `types` directory. Make sure the versions match.

You may need to use [type assertions](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions) to resolve some ambiguities.

If you find errors in Phaser's types, open an issue.

- [phaser3-typescript-project-template](https://github.com/phaserjs/phaser3-typescript-project-template)

### Server-side rendering

Turn it off. Phaser can't run outside a browser (and [window](https://developer.mozilla.org/en-US/docs/Web/API/Window)).

- [Using Non-SSR Friendly Components with Next.js](https://blog.bitsrc.io/using-non-ssr-friendly-components-with-next-js-916f38e8992c)
