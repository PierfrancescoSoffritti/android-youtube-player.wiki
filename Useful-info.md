# Hardware acceleration

Is important that the Activity containing the [YouTubePlayerView](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/wiki/YouTubePlayerView) is hardware accelerated. This option is enabled by default.

If you need to disable hardware acceleration in your application, you can enable it at the Activity level, as explained [here](https://developer.android.com/guide/topics/graphics/hardware-accel.html).

Disabling hardware acceleration on the Activity containing `YouTubePlayerView` may result in some weird behavior, the one I have observed so far prevents the video feed of YouTube videos from being rendered, while the audio is playing normally.

# Play YouTube videos in the background

With this library is easy to play YouTube videos when the app is not visible, just don't pause the video when the Activity is being paused or stopped.

Adding `YouTubePlayerView` as an observer to a lifecycle will automatically cause the player to pause the playback when the Activity/Fragment stops.

Therefore if you want your app to keep playing even when the Activity/Fragment is paused/stopped, just don't register it as a lifecycle observer. But remember to manually call `YouTubePlayerView.release()` when the Activity/Fragment is destroyed.

Remember that this behavior is against [YouTube terms of service](https://developers.google.com/youtube/terms/api-services-terms-of-service), therefore if you decide to allow background playback you won't be able to publish your app to the Play Store. This could be useful only if you plan to build the app for your self or if you plan to distribute it through different channels.

# minSdk

The minSdk of the library is 17, KitKat. [At this point](https://developer.android.com/about/dashboards/index.html) it doesn't make much sense for new apps to support older versions of Android.

I'm not sure how WebView will behave on older versions of Android, but technically it should be possible to lower the minSdk. If you absolutely need that, I suggest to fork the library and do some testing.