Frequently misunderstood. 😢 

Sound modes
-----------

Phaser 3 uses [Web Audio](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API), [the audio element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/audio) (“HTML5 Audio”), or no audio, depending on the device support (which you can find in `game.device.audio`). Most devices support Web Audio. 

You can disable Web Audio with

    new Phaser.Game({ audio: { disableWebAudio: true } });

or disable all audio with

    new Phaser.Game({ audio: { noAudio: true } });

Sound sources
-------------

See details in [Media container formats](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Containers) and [Web audio codec guide](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Audio_codecs). If you're publishing a game you should probably support more than one audio format.

You need to download audio assets completely before using them, whether using HTML5 Audio or Web Audio.

When loading audio, Phaser matches the media type (inferred from the URL or given by you) with the device's support for that type. If there's no match, **nothing** is downloaded any use of that sound will fail with an error. That means the game will likely freeze.

In Web Audio mode, the audio cache (`game.cache.audio`) stores [AudioBuffer](https://developer.mozilla.org/en-US/docs/Web/API/AudioBuffer). In HTML5 Audio mode, it stores arrays of [audio element](https://developer.mozilla.org/en-US/docs/Web/API/HTMLAudioElement).

Sound manager
-------------

There is one global sound manager, available on `game.sound` or `this.sound` on a scene. You can think of it as an audio player.

Sounds
------

These are like audio tracks.

If you need to play a sound through once, use `play()`:

    this.sound.play('kapow');

That's it. Repeat as necessary.

If you need to pause, stop, or monitor a sound, use `add()`:

```js
const kapowSound1 = this.sound.add('kapow');

kapowSound1.play();
```

For simultaneous plays from the same source, add multiple sounds (remember these are like tracks):

    const kapowSound2 = this.sound.add('kapow');

**You should discard those** when finished with them:

    kapowSound1.destroy();

