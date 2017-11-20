The [PlayerUIController](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/wiki/PlayerUIController) has a dedicated menu button.

You can use this methods to control the button's behavior:
``` 
void showMenuButton(boolean show);
void setCustomMenuButtonClickListener(@NonNull View.OnClickListener customMenuButtonClickListener);
```
By default the menu icon is not visible.

The default `OnClickListener` calls the method `show()` of the `YouTubePlayerMenu`.

## YouTubePlayerMenu
Internally the menu is represented by a `YouTubePlayerMenu`. You can see its contract [here](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/blob/master/YouTubePlayer/src/main/java/com/pierfrancescosoffritti/youtubeplayer/ui/menu/YouTubePlayerMenu.java).

You can get a reference of the `YouTubePlayerMenu` from the `PlayerUIController`, using the method
`PlayerUIController.getMenu()`. You can add your own implementation of `YouTubePlayerMenu` using `PlayerUIController.setMenu(YouTubePlayerMenu youTubePlayerMenu)`.

### DefaultYouTubePlayerMenu
The default implementation of `YouTubePlayerMenu` (provided by the library) shows a popup window when the method `show()` is called. The popup window contains a list of `MenuItem`s. You can see the default implementation [here](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/blob/master/YouTubePlayer/src/main/java/com/pierfrancescosoffritti/youtubeplayer/ui/menu/defaultMenu/DefaultYouTubePlayerMenu.java).

Unless you want to provide a different UX to your users you can safely use the default implementation of `YouTubePlayerMenu`.

## MenuItem
`MenuItem`s are the entries in the `YouTubePlayerMenu`. They are POJOs with a String of text, an icon and an OnClickListener. [Here](https://github.com/PierfrancescoSoffritti/Android-YouTube-Player/blob/master/YouTubePlayer/src/main/java/com/pierfrancescosoffritti/youtubeplayer/ui/menu/MenuItem.java) is the implementation.

Initially the menu doesn't contain any `MenuItem`. You need to add them, using the method `YouTubePlayerMenu.addItem(MenuItem menuItem)`.