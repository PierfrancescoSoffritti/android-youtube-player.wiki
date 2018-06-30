### The documentation has been moved in the [readme of the project](https://github.com/PierfrancescoSoffritti/android-youtube-player#table-of-contents-core). This wiki is outdated.
---

You can use these methods to control the menu's behavior:
``` 
PlayerUIController.showMenuButton(boolean show);
PlayerUIController.setMenuButtonClickListener(@NonNull View.OnClickListener customMenuButtonClickListener);
```
By default the menu icon is not visible.

The default `OnClickListener` shows the default menu.

## YouTubePlayerMenu
Internally the menu is represented by a `YouTubePlayerMenu`. You can see its contract [here](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/blob/master/YouTubePlayer/src/main/java/com/pierfrancescosoffritti/youtubeplayer/ui/menu/YouTubePlayerMenu.java).

You can get a reference of the `YouTubePlayerMenu` from the `PlayerUIController`, using the method
`PlayerUIController.getMenu()`.

You can add your own implementation of `YouTubePlayerMenu` using `PlayerUIController.setMenu(YouTubePlayerMenu youTubePlayerMenu)`.

### DefaultYouTubePlayerMenu
The default implementation of `YouTubePlayerMenu` (provided by the library) shows a popup window when its `show()` method is called. The popup window contains a list of `MenuItem`s. You can see the default implementation [here](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/blob/master/YouTubePlayer/src/main/java/com/pierfrancescosoffritti/youtubeplayer/ui/menu/defaultMenu/DefaultYouTubePlayerMenu.java).

Unless you want to provide a different UX to your users you can safely use the default implementation of `YouTubePlayerMenu`.

Initially the menu doesn't contain any `MenuItem`. You need to add them, using the method `YouTubePlayerMenu.addItem(MenuItem menuItem)`.

## MenuItem
`MenuItem`s are the entries in the `YouTubePlayerMenu`. They are POJOs with a String of text, an icon and an OnClickListener. [Here](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/blob/master/YouTubePlayer/src/main/java/com/pierfrancescosoffritti/youtubeplayer/ui/menu/MenuItem.java) is the implementation.