### The documentation has been moved in the [readme of the project](https://github.com/PierfrancescoSoffritti/android-youtube-player#table-of-contents-core). This wiki is outdated.
---

A [YouTubePlayerListener](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/blob/master/YouTubePlayer/src/main/java/com/pierfrancescosoffritti/youtubeplayer/player/YouTubePlayerListener.java) is used to receive events from a [YouTubePlayer](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/wiki/YouTubePlayer).

During its existence a `YouTubePlayer` will constantly launch events, you can listen to them by adding a `YouTubePlayerListener` to the `YouTubePlayer`.

You can easily add a `YouTubePlayerListener` to your `YouTubePlayer` using this methods:
```
YouTubePlayer.addListener(YouTubePlayerListener listener);
YouTubePlayer.removeListener(YouTubePlayerListener listener);
```

If you don't want to implement all the methods from `YouTubePlayerListener`, you can extend `AbstractYouTubePlayerListener` instead of implementing `YouTubePlayerListener`.

For more information on the methods defined in the `YouTubePlayerListener` interface, please refer to the documentation defined above each method [here](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/blob/master/YouTubePlayer/src/main/java/com/pierfrancescosoffritti/youtubeplayer/player/YouTubePlayerListener.java).