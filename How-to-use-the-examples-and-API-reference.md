The [examples](http://phaser.io/examples) and [API reference](https://photonstorm.github.io/phaser3-docs/index.html) are often misunderstood. 😞 Together they can show you just about everything about Phaser 3, but it does take a bit of study on your part. Be patient. With practice you'll get better at finding what you need to know.

Break down your ideas into subtasks. _How do I make a TileSprite blink when you click on it?_ is at least three tasks:

- [create a TileSprite](http://phaser.io/examples/v3/view/game-objects/tile-sprite/example)
- [handle a pointer down event on a game object](http://phaser.io/examples/v3/view/input/game-object/on-down-event)
- [change a game object's alpha](http://phaser.io/examples/v3/view/display/alpha/single-alpha)

Mini-tutorial: Path Follower
----------------------------

Let's learn about Path Followers. What are they?

From the [API reference](https://photonstorm.github.io/phaser3-docs/index.html), chose **Game Objects** ▸ [Path Follower](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.PathFollower.html).

> A PathFollower is a Sprite Game Object with some extra helpers to allow it to follow a Path automatically.
> 
> Anything you can do with a standard Sprite can be done with this PathFollower, such as animate it, tint it, scale it and so on.
> 
> PathFollowers are bound to a single Path at any one time and can traverse the length of the Path, from start to finish, forwards or backwards, or from any given point on the Path to its end. They can optionally rotate to face the direction of the path, be offset from the path coordinates or rotate independently of the Path.

Let's find some examples. This is tricky, because Path Follower isn't in [http://phaser.io/examples/v3/category/game-objects](Game Objects) with the others; it's in [Paths/Followers](http://phaser.io/examples/v3/category/paths/followers). Now we see

> - Basic Follower
> - Change Path
> - Mass Followers
> - Multi Curve Path
> - Path From Json
> - Path From Json All Types
> - Pause And Resume
> - Rotate To Path
> - Rotation Offset
> - Sparkle Trail
> - Start At
> - Wave Path
> - Yoyo Follower

Let's look at [Basic Follower](http://phaser.io/examples/v3/view/paths/followers/basic-follower). (Most categories have a "basic" or "simple" example.) We can skip to `create()` since the rest is pretty standard. Condensed a bit, there is

```js
var points = [50, 400, 200, 200, 350, 300, 500, 500, 700, 400];
var curve = new Phaser.Curves.Spline(points);
// […]
var ball1 = this.add.follower(curve, 50, 350, 'ball');
// […]
//  Providing just a number sets the duration for following the path
ball1.startFollow(4000);
```

We can identify `Phaser.Curves.Spline`. From the API reference again, choose **Classes** ▸ [Phaser.Curves.Spline](https://photonstorm.github.io/phaser3-docs/Phaser.Curves.Spline.html):

> Create a smooth 2d spline curve from a series of points.

For `this.add.follower()`, choose **Scene** (`this` is the scene) ▸ [add](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.GameObjectFactory.html) and jump to [follower()](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.GameObjectFactory.html#follower).
