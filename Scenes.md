Scenes are the "worlds" of your Phaser game and where you will do most of your work.

## Problems restarting a scene

Causes include:

- Your own state variables haven't been reset
- You're working on an invalid object from the previous scene cycle, e.g. a game object or camera
  - Often, a destroyed game object's method is still registered to an event emitter

### Examples

```js
let gameOver = false;

function update() {
  if (gameOver) {
    // GAME OVER :(
  }
}
```

After restart it's _GAME OVER_ immediately. Rewrite as

```js
let gameOver;

function init() {
  gameOver = false;
}

function update() {
  if (gameOver) {
    // GAME OVER :(
  }
}
```
