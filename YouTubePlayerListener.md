A [YouTubePlayerListener](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/blob/master/YouTubePlayer/src/main/java/com/pierfrancescosoffritti/youtubeplayer/player/YouTubePlayerListener.java) is used to receive information from a [YouTubePlayer](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/wiki/YouTubePlayer).

During its existence a `YouTubePlayer` will constantly launch events, you can easily listen to all of them adding a `YouTubePlayerListener` to it (or an `AbstractYouTubePlayerListener`, if you don't want to implement all the methods of the `YouTubePlayerListener` interface).

You can easily add a `YouTubePlayerListener` to your `YouTubePlayer` using this methods:
```
YouTubePlayer.addListener(YouTubePlayerListener listener);
YouTubePlayer.removeListener(YouTubePlayerListener listener);
```

For more information on the methods defined in the `YouTubePlayerListener` interface, please refer to the documentation defined above each method [here](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/blob/master/YouTubePlayer/src/main/java/com/pierfrancescosoffritti/youtubeplayer/player/YouTubePlayerListener.java).