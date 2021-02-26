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

Let's find some examples. This is tricky, because Path Follower isn't in [Game Objects](http://phaser.io/examples/v3/category/game-objects) with the others; it's in [Paths/Followers](http://phaser.io/examples/v3/category/paths/followers). Now we see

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

We can identify `Phaser.Curves.Spline`: choose **Classes** ▸ [Phaser.Curves.Spline](https://photonstorm.github.io/phaser3-docs/Phaser.Curves.Spline.html):

> Create a smooth 2d spline curve from a series of points.

And `this.add.follower()`: **Scene** (`this` is the scene) ▸ [add](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.GameObjectFactory.html) and jump to [follower()](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.GameObjectFactory.html#follower). Or search for `this.add.follower` in Phaser Chains.

> #### follower(path, x, y, texture [, frame])
> 
> Creates a new PathFollower Game Object and adds it to the Scene. […]
> 
> Parameters:
> 
> | Name | Type               | Argument | Description                                 |
> | ---- | ------------------ | -------- | ------------------------------------------- |
> | path | Phaser.Curves.Path |          | The Path this PathFollower is connected to. |

Actually, `path` can be a [Phaser.Curves.Curve](https://photonstorm.github.io/phaser3-docs/Phaser.Curves.Curve.html) as well, like our `Phaser.Curves.Spline`. 

The other parameters we already know from [this.add.sprite()](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.GameObjectFactory.html#sprite).

Finally, `startFollow()`: from [PathFollower](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.PathFollower.html) again, jump to the [startFollow](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.PathFollower.html#startFollow) method. Or search for `PathFollower.startFollow` in Phaser Chains.

> #### startFollow( [config] [, startAt])
> 
> Starts this PathFollower following its given Path. […]

Indeed, `config` can be a number, like in our example (`4000`). Both arguments are optional, so we could call it like

```js
ball1.startFollow();
```

Now the ball moves faster.

Let's try [Yoyo Follower](http://phaser.io/examples/v3/view/paths/followers/yoyo-follower), that looks fun.

We have a different curve here:

```js
var curve = new Phaser.Curves.CubicBezier(startPoint, controlPoint1, controlPoint2, endPoint);
```

But the follower looks much the same:

```js
var ball = this.add.follower(curve, 50, 260, 'ball');
```

`startFollow()` is different, though. Here is our config object:

```js
ball.startFollow({
    duration: 3000,
    yoyo: true,
    ease: 'Sine.easeInOut'
});
```

Returning to [startFollow](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.PathFollower.html#startFollow), we see that `config` is actually a union of two config types, [PathConfig](https://photonstorm.github.io/phaser3-docs/Phaser.Types.GameObjects.PathFollower.html#.PathConfig) and [NumberTweenBuilderConfig](https://photonstorm.github.io/phaser3-docs/Phaser.Types.Tweens.html#.NumberTweenBuilderConfig).

Let's check [PathConfig](https://photonstorm.github.io/phaser3-docs/Phaser.Types.GameObjects.PathFollower.html#.PathConfig): there is `duration`, default `1000`. That explains why `startFollow()` with no arguments ran faster than duration `4000`. The other config properties here we haven't used, but we can guess where to find them: `rotateToPath` is probably in [Rotate To Path](http://phaser.io/examples/v3/view/paths/followers/rotate-to-path); `rotationOffset` in [Rotation Offset](http://phaser.io/examples/v3/view/paths/followers/rotation-offset); and `startAt` in [Start At](http://phaser.io/examples/v3/view/paths/followers/start-at).

Now [NumberTweenBuilderConfig](https://photonstorm.github.io/phaser3-docs/Phaser.Types.Tweens.html#.NumberTweenBuilderConfig): here are `ease` and `yoyo` and some other properties we may know from Tweens. Try adding `loop: true` or `delay: 500` to our `startFollow()` config and see what happens.

As for the rest in this category:

- [Change Path](http://phaser.io/examples/v3/view/paths/followers/change-path) introduces a new method, [setPath()](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.PathFollower.html#setPath).
- [Pause and Resume](http://phaser.io/examples/v3/view/paths/followers/pause-and-resume) use [pauseFollow()](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.PathFollower.html#pauseFollow) and [resumeFollow()](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.PathFollower.html#resumeFollow), naturally.