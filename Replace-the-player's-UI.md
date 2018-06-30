### The documentation has been moved in the [readme of the project](https://github.com/PierfrancescoSoffritti/android-youtube-player#table-of-contents-core). This wiki is outdated.
---

`YouTubePlayerView`'s method
```
View inflateCustomPlayerUI(@LayoutRes int customUILayoutID)
```
can be used to replace the default UI of the player.

This method takes in the id of a layout resource. The method returns the View object corresponding to the inflated layout. The default UI of the player is removed and replaced with the new UI.

After calling this method, the default [PlayerUIController](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/wiki/PlayerUIController) won't be available anymore. Calling `YouTubePlayerView.getPlayerUIController()` will throw an exception.

You are now required to manage your custom UI with your own code. Meaning: you should write your own class to manage the UI. A simple but complete example can be seen [here, in the sample app](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/tree/master/sample/src/main/java/com/pierfrancescosoffritti/androidyoutubeplayersample/examples/customUIExample), I recommend you take a few minutes to read it, it should be trivial to understand.

Example (taken from sample app):

```
View customPlayerUI = youTubePlayerView.inflateCustomPlayerUI(R.layout.custom_player_ui);

youTubePlayerView.initialize(youTubePlayer -> {

  CustomPlayerUIController customPlayerUIController = new CustomPlayerUIController(this, customPlayerUI, youTubePlayer, youTubePlayerView);
  youTubePlayer.addListener(customPlayerUIController);
  youTubePlayerView.addFullScreenListener(customPlayerUIController);

  // ...
}, true);
```
A post on this topic is available [here](https://medium.com/@soffritti.pierfrancesco/customize-android-youtube-players-ui-9f32da9e8505).

Sample app example:

![Sample app example](https://media.giphy.com/media/SradsoNdy1DNVGHGy5/giphy.gif)