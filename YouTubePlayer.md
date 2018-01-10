The YouTubePlayer is the component responsible for controlling the playback. You can see its contract [here](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/blob/master/YouTubePlayer/src/main/java/com/pierfrancescosoffritti/youtubeplayer/player/YouTubePlayer.java).

You can only get a reference to the YouTubePlayer when [initializing the YouTubePlayerView](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/wiki/YouTubePlayerView#initialization).

## Events
During its existence the player will constantly launch events, you can easily listen to all of them adding a [YouTubePlayerListener](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/blob/master/YouTubePlayer/src/main/java/com/pierfrancescosoffritti/youtubeplayer/player/YouTubePlayerListener.java) to it (or an AbstractYouTubePlayerListener, if you don't want to implement all the methods of the interface).

To do that use these methods
```
YouTubePlayer.addListener(YouTubePlayerListener listener);
YouTubePlayer.removeListener(YouTubePlayerListener listener);
```

