### The documentation has been moved in the [readme of the project](https://github.com/PierfrancescoSoffritti/android-youtube-player#table-of-contents-core). This wiki is outdated.
---

# Track the state of a YouTubePlayer object
To track the state of a YouTubePlayer object you simply need to listen to its `onStateChange()` method calls.
To make this even simpler, the library provides an utility class called `YouTubePlayerStateTracker`.

To use it you simply need to create an instance of `YouTubePlayerStateTracker` and add it as listener to the YouTubePlayer object you want to track. From there you will be able to get the internal state of the player using your tracker.

```
YouTubePlayerStateTracker tracker = new YouTubePlayerStateTracker();
youTubePlayer.addListener(tracker);

tracker.getCurrentState();
tracker.getCurrentSecond();
tracker.getVideoDuration();
tracker.getVideoId();
```
