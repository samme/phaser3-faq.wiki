On the web
----------

Fork/remix:

- [Glitch Phaser 3 game template](https://glitch.com/edit/#!/phaser-3-game-template)
- [Codepen first Phaser 3 game](https://codepen.io/samme/pen/XYJaQE)
- [Codepen Phaser 3 game template](https://codepen.io/samme/pen/YeEWom)
- [Codesandbox Phaser 3 with Parcel](https://codesandbox.io/s/phaser-3-with-parcel-11zdm)

On your computer
----------------

You will need [a web server](https://github.com/samme/phaser3-faq/wiki/Web-servers).

Download Phaser
---------------

CDN
---

I use [Phaser on jsDelivr](https://www.jsdelivr.com/package/npm/phaser), e.g., 

```html
<script src="https://cdn.jsdelivr.net/npm/phaser@3.55.2/dist/phaser.js" integrity="sha256-SUsGCepd5yz53CJAE0MkfQGpVapI+SZw8SGGgpZBg4E=" crossorigin="anonymous"></script>
```

You can choose any script in the `dist` directory, and you can switch versions in the dropdown menu.

Modules
-------

Phaser 3 is a CommonJS module, not an ES module. 

NPM
---

You could use npm by itself, but most people use it together with a bundler.

    npm install phaser

You may want to stay within a minor version, e.g.

    npm install phaser@~3.55

Bundlers
--------


