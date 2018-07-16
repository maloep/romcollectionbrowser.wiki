<img src="./images/screen_editrc_artwork_2.2.2.jpg">

To edit your Rom Collections just fade in the options menu (pressing LEFT in vertical game lists and UP in horizontal game lists) and select "Edit Rom Collection". You can edit all your Rom Collections in this dialog and changes to all Rom Collections will be saved if you select "Save changes".

# Rom Collection #
With the Rom Collection selector you can select which Rom Collection you want to edit. All controls in the dialog will be updated with the data of the selected Rom Collection.

# Media type #
Media types are logical types of your artwork or video files (e.g. boxfront, screenshot, gameplay, ...).

With the "Media type" selector you can select which media type you want to edit. "Media path" and "Media file mask" will be updated with the values of the selected media type.

## Media path ##
The path to your image or video files of the selected media type. RCB will use this path to search for available artwork or to store artwork while scraping from online sources. In this dialog you can directly navigate to the folder.

## Media file mask ##
The file mask used to search for media files in the specified folder. You can use the following placeholders: %GAME%, %ROMCOLLECTION%, %PUBLISHER%, %DEVELOPER% (will be replaced with the according game property). If you have a Game "Mygame" its rom file may be named "Mygame.zip". All screenshots must be named "Mygame.jpg" (or png, gif, ...).

Usually you should use `.*` as file extension unless you are certain that all your artwork file use the same file extension.

## Remove media path ##
Removes an existing media path. You have to choose which type you want to remove.

## Add media path ##
Adds a new media path. You have to choose the type of the new path. After that you can edit path and file mask of the selected artwork type.