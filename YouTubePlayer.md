The YouTubePlayer is the component responsible for controlling the playback. You can see its contract [here](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/blob/master/YouTubePlayer/src/main/java/com/pierfrancescosoffritti/youtubeplayer/player/YouTubePlayer.java).

You can only get a reference to the YouTubePlayer when [initializing the YouTubePlayerView](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/wiki/YouTubePlayerView#initialization).

## Events
During its existence the player will constantly launch events, you can easily listen to all of them adding a [YouTubePlayerListener](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/blob/master/YouTubePlayer/src/main/java/com/pierfrancescosoffritti/youtubeplayer/player/YouTubePlayerListener.java) to it (or an AbstractYouTubePlayerListener, if you don't want to implement all the methods of the interface).

To do that use these methods
```
YouTubePlayer.addListener(YouTubePlayerListener listener);
YouTubePlayer.removeListener(YouTubePlayerListener listener);
```

## Player state
The player has a state, that changes accordingly to the playback. The states in which the player can be are the same of the YouTube [IFrame Player API](https://developers.google.com/youtube/iframe_api_reference#Playback_status).

`int UNKNOWN = -10;`
`int UNSTARTED = -1;`
`int ENDED = 0;`
`int PLAYING = 1;`
`int PAUSED = 2;`
`int BUFFERING = 3;`
`int VIDEO_CUED = 5;`

The constants definition can be found [here](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/blob/master/YouTubePlayer/src/main/java/com/pierfrancescosoffritti/youtubeplayer/player/PlayerConstants.java). Is recommended to use the constants definition instead of the integer values.

Is possible to retrieve the current state of the player using the `int getCurrentState()` method.

Is recommended to use a `YouTubePlayerListener` to observe state changes as soon as they happen.